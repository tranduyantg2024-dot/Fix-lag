# Fix-lag
Đang thử nghiệm
-- FpsMenu: LocalScript, đặt trong StarterPlayer > StarterPlayerScripts
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local UserInputService = game:GetService("UserInputService")
local Stats = game:GetService("Stats")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local FPS_CAO = 45   -- từ mức này: cầu vồng
local FPS_THAP = 20  -- dưới mức này: đỏ, ở giữa: vàng
local BATCH = 300    -- số vật thể xử lý mỗi khung hình (máy yếu thì giảm)

local TAM_NHIN = { 500, 350, 250, 150, 80 } -- các mức tầm nhìn (stud)
local khoangCach = 350 -- "Ẩn ... ở xa": xa hơn mức này thì ẩn
local khoangCachCu = nil
local rangeButtons = {} -- các nút chọn tầm nhìn (tạo ở phần giao diện)
local BATCH_XA = 2000 -- số vật kiểm tra khoảng cách mỗi khung hình

local function setDistance(value)
	khoangCach = value
	for muc, button in rangeButtons do
		button.BackgroundColor3 = muc == value and Color3.fromRGB(92, 72, 220) or Color3.fromRGB(40, 37, 62)
	end
end
local FPS_TU_DONG = 30 -- "Tự bật": FPS thấp hơn mức này thì bật nhóm cơ bản
local CHI_TIET_NHO = 3 -- vật có đường chéo dưới mức này (stud) là chi tiết nhỏ
local FOV_HEP = 55 -- góc nhìn khi bật "Thu hẹp góc nhìn"
-- MỚI: tên (chữ thường) để nhận ra cây cỏ và hiệu ứng, thêm tên trong map của bạn vào đây
local TEN_CAY_CO = { "leaf", "leaves", "grass", "bush", "flower", "foliage" }
local TEN_THU_MUC_FX = { "effects", "fx", "vfx", "debris" }
local PANEL_W, PANEL_H = 460, 290
local AFK_CFRAME = CFrame.new(0, 100000, 0) * CFrame.Angles(math.rad(90), 0, 0)
local afk, oldCameraType = false, nil
local oldFov = nil
local autoDone, lowCount = false, 0

-- ===== LƯU / KHÔI PHỤC =====
-- Nhiều chức năng có thể cùng giữ một thuộc tính: chỉ trả về giá trị gốc
-- khi chức năng cuối cùng đang giữ nó đã tắt.
local originals = {} -- obj -> prop -> { old, owners }

local function set(group, obj, prop, value)
	local props = originals[obj]
	local entry = props and props[prop]
	if entry then
		obj[prop] = value
	else
		entry = { old = obj[prop], owners = {} }
		obj[prop] = value -- lỗi thì dừng ở đây, chưa lưu gì
		if not props then
			props = {}
			originals[obj] = props
		end
		props[prop] = entry
	end
	entry.owners[group] = { value }

	local mine = group.saved[obj]
	if not mine then
		mine = {}
		group.saved[obj] = mine
	end
	mine[prop] = true
end

local function restore(group, obj)
	local mine = group.saved[obj]
	if not mine then return end
	group.saved[obj] = nil
	local props = originals[obj]
	if not props then return end

	for prop in mine do
		local entry = props[prop]
		if entry then
			entry.owners[group] = nil
			local _, other = next(entry.owners)
			local value = entry.old
			if other then
				value = other[1]
			else
				props[prop] = nil
			end
			pcall(function()
				obj[prop] = value
			end)
		end
	end
	if not next(props) then originals[obj] = nil end
end

-- ẩn khối cùng hình dán trên nó (mặt, biển hiệu) để không còn hình lơ lửng
local function hide(group, obj)
	set(group, obj, "LocalTransparencyModifier", 1)
	for _, child in obj:GetChildren() do
		if child:IsA("Decal") then
			set(group, child, "LocalTransparencyModifier", 1)
		end
	end
end

local function show(group, obj)
	for _, child in obj:GetChildren() do
		if child:IsA("Decal") then restore(group, child) end
	end
	restore(group, obj)
end

-- tìm nhân vật chứa vật này, kể cả khi vật nằm trong model con
local function characterOf(obj)
	local model = obj:FindFirstAncestorOfClass("Model")
	while model do
		if model:FindFirstChildOfClass("Humanoid") then return model end
		model = model:FindFirstAncestorOfClass("Model")
	end
	return nil
end

local function inCharacter(obj)
	return characterOf(obj) ~= nil
end

local function isOtherPlayer(obj)
	local character = characterOf(obj)
	if not character then return false end
	local other = Players:GetPlayerFromCharacter(character)
	return other ~= nil and other ~= player
end

local function isMine(obj)
	local character = player.Character
	return character ~= nil and (obj == character or obj:IsDescendantOf(character))
end

-- MỚI: tên của vật (hoặc 3 cấp cha) có trong danh sách không; exact = phải trùng cả tên
local function nameHas(obj, words, exact)
	for _ = 1, 4 do
		if not obj or obj == workspace then break end
		local name = string.lower(obj.Name)
		for _, word in words do
			if name == word or (not exact and string.find(name, word, 1, true)) then
				return true
			end
		end
		obj = obj.Parent
	end
	return false
end

-- ===== CHỨC NĂNG ẨN THEO KHOẢNG CÁCH =====
local function farGroup(name, level, filter)
	return {
		name = name,
		level = level,
		apply = function(g, obj)
			if obj:IsA("BasePart") and not obj:IsA("Terrain")
				and not g.seen[obj] and filter(obj) then
				g.seen[obj] = true
				table.insert(g.parts, obj)
			end
		end,
		loop = function(g, token)
			local count = 0
			while g.token == token do
				local i = 1
				while not afk and i <= #g.parts do
					local part = g.parts[i]
					if not part:IsDescendantOf(workspace) then
						show(g, part)
						g.seen[part] = nil
						g.parts[i] = g.parts[#g.parts]
						table.remove(g.parts)
					else
						-- trừ kích thước để sàn lớn dưới chân không bị ẩn
						local camPos = workspace.CurrentCamera.CFrame.Position
						local far = (part.Position - camPos).Magnitude - part.Size.Magnitude / 2
							> khoangCach
						if far then
							if not g.saved[part] then
								hide(g, part)
							end
						elseif g.saved[part] then
							show(g, part)
						end
						i += 1
					end
					count += 1
					if count % BATCH_XA == 0 then
						task.wait()
						if g.token ~= token then return end
					end
				end
				task.wait(0.3)
			end
		end,
	}
end

local speeds = {} -- hoạt ảnh đang bị đóng băng -> tốc độ cũ

local autoGroup = {
	name = "Tự bật khi FPS thấp",
	level = 3,
	toggled = function()
		autoDone, lowCount = false, 0
	end,
}

local farParts = farGroup("Ẩn vật ở xa", 2, function(obj)
	return not inCharacter(obj)
end)

-- MỚI: tự chỉnh tầm nhìn theo FPS (xử lý ở phần đếm FPS)
local rangeGroup = {
	name = "Tầm nhìn tự động",
	level = 3,
	needs = farParts, -- bật kèm "Ẩn vật ở xa"
}

-- MỚI: SUPER ULTRA
local ultraOn = false
local truocSuper = nil
local superGroup = {
	name = "SUPER ULTRA",
	level = 3,
	master = true,
	super = true,
	toggled = function(on)
		if on then
			truocSuper = khoangCach
			setDistance(80)
		elseif ultraOn then -- hạ từ SUPER về ULTRA
			setDistance(truocSuper or 150)
		end
	end,
}

local GROUPS = {
	{
		name = "🚀 ULTRA FIX LAG",
		master = true,
		level = 2,
		toggled = function(on)
			ultraOn = on
			if on then
				khoangCachCu = khoangCach
				setDistance(math.min(khoangCach, 150))
			else
				setDistance(khoangCachCu or 350)
			end
		end,
		apply = function(g, obj)
			if obj == Lighting then
				set(g, obj, "EnvironmentDiffuseScale", 0)
				set(g, obj, "EnvironmentSpecularScale", 0)
			elseif obj:IsA("MeshPart") and not inCharacter(obj) then
				set(g, obj, "TextureID", "")
			elseif obj:IsA("SpecialMesh") and not inCharacter(obj) then
				set(g, obj, "TextureId", "")
			end
		end,
	},

	-- ===== NHÓM CƠ BẢN =====
	{
		name = "Tắt hiệu ứng",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam")
				or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") then
				set(g, obj, "Enabled", false)
			elseif obj:IsA("Explosion") or obj:IsA("ForceField") then
				set(g, obj, "Visible", false)
			end
		end,
	},
	{
		name = "Giảm ánh sáng",
		level = 1,
		apply = function(g, obj)
			if obj == Lighting then
				set(g, obj, "GlobalShadows", false)
			elseif obj:IsA("PostEffect") or obj:IsA("Clouds") then
				set(g, obj, "Enabled", false)
			elseif obj:IsA("Atmosphere") then
				set(g, obj, "Density", 0)
			end
		end,
	},
	{
		name = "Đồ họa đơn giản",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("Terrain") then
				set(g, obj, "WaterWaveSize", 0)
				set(g, obj, "WaterWaveSpeed", 0)
				set(g, obj, "WaterReflectance", 0)
			elseif obj:IsA("BasePart") and not inCharacter(obj) then
				-- giữ nguyên độ ma sát (ví dụ sàn băng) khi đổi vật liệu
				set(g, obj, "CustomPhysicalProperties", obj.CurrentPhysicalProperties)
				set(g, obj, "Material", Enum.Material.SmoothPlastic)
				set(g, obj, "Reflectance", 0)
			elseif obj:IsA("Decal") and not inCharacter(obj) then
				set(g, obj, "Transparency", 1)
			end
		end,
	},
	{
		name = "Bỏ bầu trời tùy chỉnh",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("Sky") then
				set(g, obj, "Parent", nil)
			end
		end,
	},
	{
		name = "Ẩn phụ kiện người khác",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("BasePart") and obj.Parent and obj.Parent:IsA("Accessory")
				and not obj:FindFirstAncestor(player.Name) then
				set(g, obj, "Transparency", 1)
			end
		end,
	},
	{
		name = "Ẩn chữ nổi & tên",
		level = 1,
		ui = true, -- quét cả PlayerGui
		apply = function(g, obj)
			if obj:IsA("BillboardGui") then
				set(g, obj, "Enabled", false)
			elseif obj:IsA("Humanoid") and not isMine(obj) then
				set(g, obj, "DisplayDistanceType", Enum.HumanoidDisplayDistanceType.None)
			end
		end,
	},
	{
		name = "Tắt đèn",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("Light") then
				set(g, obj, "Enabled", false)
			end
		end,
	},
	{
		name = "Tắt viền sáng",
		level = 1,
		ui = true,
		apply = function(g, obj)
			if obj:IsA("Highlight") then
				set(g, obj, "Enabled", false)
			end
		end,
	},
	{
		name = "Xóa vân PBR",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("SurfaceAppearance") and not inCharacter(obj) then
				set(g, obj, "Parent", nil)
			end
		end,
	},
	{ -- MỚI
		name = "Chặn hạt bắn theo đợt",
		level = 1,
		apply = function(g, obj)
			-- Emit() vẫn bắn hạt dù Enabled = false, nên cho hạt sống 0 giây
			if obj:IsA("ParticleEmitter") then
				set(g, obj, "Lifetime", NumberRange.new(0))
			end
		end,
	},
	{ -- MỚI
		name = "Ẩn phụ kiện của mình",
		level = 1,
		apply = function(g, obj)
			if obj:IsA("BasePart") and obj.Parent and obj.Parent:IsA("Accessory") and isMine(obj) then
				set(g, obj, "Transparency", 1)
			end
		end,
	},

	-- ===== NHÓM MẠNH =====
	{
		name = "Ẩn người chơi khác",
		level = 3,
		super = true,
		apply = function(g, obj)
			if not isOtherPlayer(obj) then return end
			if obj:IsA("BasePart") then
				hide(g, obj)
			elseif obj:IsA("Decal") then
				set(g, obj, "LocalTransparencyModifier", 1)
			elseif obj:IsA("Humanoid") then
				set(g, obj, "DisplayDistanceType", Enum.HumanoidDisplayDistanceType.None)
			elseif obj:IsA("BillboardGui") or obj:IsA("ParticleEmitter") or obj:IsA("Trail")
				or obj:IsA("Beam") or obj:IsA("Highlight") then
				set(g, obj, "Enabled", false)
			end
		end,
	},
	farParts,
	farGroup("Ẩn người & NPC ở xa", 2, function(obj)
		return inCharacter(obj) and not isMine(obj)
	end),
	{
		name = "Bỏ quần áo người khác",
		level = 2,
		apply = function(g, obj)
			if isMine(obj) then return end
			if obj:IsA("Shirt") then
				set(g, obj, "ShirtTemplate", "")
			elseif obj:IsA("Pants") then
				set(g, obj, "PantsTemplate", "")
			elseif obj:IsA("ShirtGraphic") then
				set(g, obj, "Graphic", "")
			elseif obj:IsA("WrapLayer") then -- quần áo 3D, khá nặng
				local part = obj.Parent
				if part and part:IsA("BasePart") then hide(g, part) end
				set(g, obj, "Enabled", false)
			end
		end,
	},
	{
		name = "Ẩn chi tiết nhỏ",
		level = 2,
		apply = function(g, obj)
			if obj:IsA("BasePart") and not obj:IsA("Terrain") and obj.Size.Magnitude < CHI_TIET_NHO
				and obj.Parent and not obj.Parent:IsA("Accessory") and not inCharacter(obj) then
				set(g, obj, "Transparency", 1)
			end
		end,
	},
	{
		name = "Tắt bảng & video",
		level = 2,
		ui = true,
		apply = function(g, obj)
			if obj:IsA("SurfaceGui") then
				set(g, obj, "Enabled", false)
			elseif obj:IsA("VideoFrame") then
				set(g, obj, "Playing", false)
			end
		end,
	},
	{ -- MỚI
		name = "Đơn giản người & NPC",
		level = 2,
		apply = function(g, obj)
			if isMine(obj) or not inCharacter(obj) then return end
			if obj:IsA("BasePart") then
				set(g, obj, "CustomPhysicalProperties", obj.CurrentPhysicalProperties)
				set(g, obj, "Material", Enum.Material.SmoothPlastic)
				if obj:IsA("MeshPart") then set(g, obj, "TextureID", "") end
			elseif obj:IsA("SpecialMesh") then
				set(g, obj, "TextureId", "")
			elseif obj:IsA("SurfaceAppearance") then
				set(g, obj, "Parent", nil)
			end
		end,
	},
	{ -- MỚI
		name = "Ẩn lá, cỏ, hoa",
		level = 2,
		apply = function(g, obj)
			if obj:IsA("BasePart") and not obj:IsA("Terrain") and not obj.CanCollide
				and not inCharacter(obj) and nameHas(obj, TEN_CAY_CO) then
				hide(g, obj)
			end
		end,
	},
	{
		name = "Tắt khung 3D trong UI",
		level = 3,
		ui = true,
		apply = function(g, obj)
			if obj:IsA("ViewportFrame") then
				set(g, obj, "Visible", false)
			end
		end,
	},

	-- ===== CHỈ BẬT BẰNG TAY =====
	{
		name = "Ẩn NPC",
		level = 3,
		apply = function(g, obj)
			if obj:IsA("BasePart") then
				local model = characterOf(obj)
				if model and not Players:GetPlayerFromCharacter(model) then
					hide(g, obj)
				end
			end
		end,
	},
	{
		name = "Đứng hình người/NPC khác",
		level = 3,
		super = true,
		toggled = function(on)
			if not on then
				for track, speed in speeds do
					pcall(track.AdjustSpeed, track, speed)
				end
				table.clear(speeds)
			end
		end,
		apply = function(g, obj)
			if obj:IsA("Animator") and not isMine(obj) then
				g.seen[obj] = true
			end
		end,
		loop = function(g, token)
			while g.token == token do
				for animator in g.seen do
					if not animator:IsDescendantOf(workspace) then
						g.seen[animator] = nil
					elseif not isMine(animator) then
						for _, track in animator:GetPlayingAnimationTracks() do
							if track.Speed ~= 0 then
								speeds[track] = track.Speed
								track:AdjustSpeed(0)
							end
						end
					end
				end
				for track in speeds do
					if not track.IsPlaying then speeds[track] = nil end
				end
				task.wait(0.5)
			end
		end,
	},
	{
		name = "Ẩn kính & vật trong mờ",
		level = 3,
		super = true,
		apply = function(g, obj)
			if obj:IsA("BasePart") and not obj:IsA("Terrain") and not inCharacter(obj)
				and obj.Transparency > 0.05 and obj.Transparency < 1 then
				hide(g, obj)
			end
		end,
	},
	{
		name = "Ẩn đồ đi xuyên được",
		level = 3,
		apply = function(g, obj)
			if obj:IsA("BasePart") and not obj:IsA("Terrain") and not inCharacter(obj)
				and not obj.CanCollide then
				hide(g, obj)
			end
		end,
	},
	{
		name = "Thu hẹp góc nhìn",
		level = 3,
		super = true,
		toggled = function(on)
			local camera = workspace.CurrentCamera
			if on then
				oldFov = camera.FieldOfView
				camera.FieldOfView = FOV_HEP
			else
				camera.FieldOfView = oldFov or 70
			end
		end,
	},
	{
		name = "Treo máy (AFK)",
		level = 3,
		toggled = function(on)
			local camera = workspace.CurrentCamera
			afk = on
			if on then
				oldCameraType = camera.CameraType
				camera.CameraType = Enum.CameraType.Scriptable
				camera.CFrame = AFK_CFRAME
			else
				camera.CameraType = oldCameraType or Enum.CameraType.Custom
			end
		end,
	},
	{ -- MỚI
		name = "Ẩn hiệu ứng chiêu",
		level = 3,
		super = true,
		apply = function(g, obj)
			if inCharacter(obj) or not nameHas(obj, TEN_THU_MUC_FX, true) then return end
			if obj:IsA("BasePart") and not obj:IsA("Terrain") then
				hide(g, obj)
			elseif obj:IsA("Decal") then
				set(g, obj, "LocalTransparencyModifier", 1)
			elseif obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
				set(g, obj, "Enabled", false)
			end
		end,
	},
	rangeGroup,
	autoGroup,
	superGroup,
}

-- Quên các vật đã bị xóa khỏi game để không tốn thêm RAM
task.spawn(function()
	while true do
		task.wait(30)
		local objects = {}
		for obj in originals do
			table.insert(objects, obj)
		end
		for i, obj in objects do
			local props = originals[obj]
			if props then
				local parent = obj.Parent
				if props.Parent then parent = props.Parent.old end -- do mình gỡ ra
				local alive = parent ~= nil and (parent == game or parent:IsDescendantOf(game))
				if not alive then
					originals[obj] = nil
					for _, g in GROUPS do
						g.saved[obj] = nil
					end
				end
			end
			if i % BATCH == 0 then task.wait() end
		end
	end
end)

-- ===== GIAO DIỆN =====
local NEN = Color3.fromRGB(24, 22, 38)
local THE = Color3.fromRGB(40, 37, 62)
local TIM = Color3.fromRGB(92, 72, 220)
local CHU = Color3.fromRGB(242, 241, 250)
local CHU_MO = Color3.fromRGB(175, 170, 208)
local MAU_XANH = Color3.fromRGB(64, 210, 140)
local MAU_VANG = Color3.fromRGB(255, 205, 70)
local MAU_DO = Color3.fromRGB(255, 90, 90)
local CAM = Color3.fromRGB(226, 106, 48)
local DO_SUPER = Color3.fromRGB(196, 40, 80)

local gui = Instance.new("ScreenGui")
gui.Name = "FpsMenu"
gui.ResetOnSpawn = false
gui.Parent = playerGui

local function corner(obj, radius)
	local c = Instance.new("UICorner")
	c.CornerRadius = radius or UDim.new(0, 8)
	c.Parent = obj
	return c
end

local function makeStroke(parent, thickness, transparency)
	local s = Instance.new("UIStroke")
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	s.Thickness = thickness
	s.Transparency = transparency
	s.Parent = parent
	return s
end

local function makeButton(parent, text, order)
	local b = Instance.new("TextButton")
	b.LayoutOrder = order
	b.BackgroundColor3 = THE
	b.BorderSizePixel = 0
	b.TextColor3 = CHU
	b.Font = Enum.Font.GothamBold
	b.TextSize = 13
	b.Text = text
	b.Parent = parent
	corner(b)
	return b
end

local function makeFrame(parent, position, size, color)
	local f = Instance.new("Frame")
	f.Position = position
	f.Size = size
	f.BorderSizePixel = 0
	f.Parent = parent
	if color then
		f.BackgroundColor3 = color
		corner(f)
	else
		f.BackgroundTransparency = 1
	end
	return f
end

local function makeText(parent, text, textSize, color, position, size, font)
	local label = Instance.new("TextLabel")
	label.BackgroundTransparency = 1
	label.Position = position
	label.Size = size
	label.Font = font or Enum.Font.Gotham
	label.TextSize = textSize
	label.TextColor3 = color
	label.TextWrapped = true
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.TextYAlignment = Enum.TextYAlignment.Top
	label.Text = text
	label.Parent = parent
	return label
end

-- bong bóng FPS (thu gọn)
local holder = makeFrame(gui, UDim2.new(0, 12, 0.2, 0), UDim2.fromOffset(58, 58))

local fpsButton = makeButton(holder, "...", 0)
fpsButton.Size = UDim2.fromScale(1, 1)
fpsButton.BackgroundColor3 = NEN
fpsButton.TextSize = 17
fpsButton:FindFirstChildOfClass("UICorner").CornerRadius = UDim.new(1, 0)

local stroke = makeStroke(fpsButton, 2, 0)
local halo = makeFrame(fpsButton, UDim2.new(), UDim2.fromScale(1, 1))
corner(halo, UDim.new(1, 0))
local glow = makeStroke(halo, 6, 0.7)

-- bảng chính (mở ra thay chỗ bong bóng)
local panel = makeFrame(holder, UDim2.new(), UDim2.fromOffset(PANEL_W, PANEL_H), NEN)
panel.Active = true
panel.Visible = false
panel:FindFirstChildOfClass("UICorner").CornerRadius = UDim.new(0, 14)
makeStroke(panel, 1.5, 0).Color = TIM
local panelScale = Instance.new("UIScale")
panelScale.Parent = panel

local header = makeButton(panel, "", 0)
header.Size = UDim2.new(1, -44, 0, 40)
header.BackgroundTransparency = 1
header.AutoButtonColor = false
makeText(header, "Giảm lag", 16, CHU, UDim2.fromOffset(14, 11), UDim2.fromOffset(90, 20), Enum.Font.GothamBlack)
local info = makeText(header, "Giữ đây để kéo", 12, CHU_MO, UDim2.fromOffset(124, 14), UDim2.new(1, -128, 0, 16))

local closeButton = makeButton(panel, "X", 0)
closeButton.Position = UDim2.new(1, -38, 0, 6)
closeButton.Size = UDim2.fromOffset(30, 30)

-- cột trái: chọn trang
local TEN_THE = { "Tổng quan", "Cơ bản", "Mạnh", "Bật tay" }
local currentTab = 1
local navs, pages, grids = {}, {}, {}
for i, name in TEN_THE do
	local nav = makeButton(panel, name, i)
	nav.Position = UDim2.fromOffset(8, 44 + (i - 1) * 40)
	nav.Size = UDim2.fromOffset(108, 36)
	navs[i] = nav
	pages[i] = makeFrame(panel, UDim2.fromOffset(124, 44), UDim2.new(1, -132, 1, -52))
end

local offButton = makeButton(panel, "Tắt hết", 0)
offButton.Position = UDim2.new(0, 8, 1, -44)
offButton.Size = UDim2.fromOffset(108, 36)
offButton.BackgroundColor3 = Color3.fromRGB(110, 44, 62)

-- 3 trang chức năng: lưới 2 cột
for level = 1, 3 do
	local top = level == 2 and 40 or 0
	local grid = Instance.new("ScrollingFrame")
	grid.Position = UDim2.fromOffset(0, top)
	grid.Size = UDim2.new(1, 0, 1, -top)
	grid.BackgroundTransparency = 1
	grid.BorderSizePixel = 0
	grid.ScrollBarThickness = 4
	grid.ScrollingDirection = Enum.ScrollingDirection.Y
	grid.CanvasSize = UDim2.new()
	grid.AutomaticCanvasSize = Enum.AutomaticSize.Y
	grid.Parent = pages[level + 1]

	local padding = Instance.new("UIPadding")
	padding.PaddingRight = UDim.new(0, 8)
	padding.Parent = grid

	local layout = Instance.new("UIGridLayout")
	layout.CellSize = UDim2.new(0.5, -4, 0, 66)
	layout.CellPadding = UDim2.fromOffset(6, 6)
	layout.SortOrder = Enum.SortOrder.LayoutOrder
	layout.Parent = grid
	grids[level] = grid
end

-- chọn tầm nhìn (trang "Mạnh")
makeText(pages[3], "Tầm nhìn", 12, CHU_MO, UDim2.fromOffset(0, 10), UDim2.fromOffset(64, 16))
for i, muc in TAM_NHIN do
	local b = makeButton(pages[3], tostring(muc), i)
	b.Position = UDim2.fromOffset(66 + (i - 1) * 53, 0)
	b.Size = UDim2.fromOffset(49, 32)
	b.Activated:Connect(function()
		setDistance(muc)
	end)
	rangeButtons[muc] = b
end
setDistance(khoangCach)

-- trang tổng quan
local home = pages[1]
local bigFps = makeText(home, "--", 48, CHU, UDim2.fromOffset(2, 0), UDim2.fromOffset(134, 50), Enum.Font.GothamBlack)
makeText(home, "FPS hiện tại", 12, CHU_MO, UDim2.fromOffset(4, 52), UDim2.fromOffset(120, 16))

local function makeStat(x, caption)
	local card = makeFrame(home, UDim2.fromOffset(x, 4), UDim2.fromOffset(90, 60), THE)
	makeText(card, caption, 11, CHU_MO, UDim2.fromOffset(8, 9), UDim2.new(1, -12, 0, 14))
	return makeText(card, "--", 15, CHU, UDim2.fromOffset(8, 31), UDim2.new(1, -12, 0, 20), Enum.Font.GothamBold)
end
local pingText = makeStat(142, "Ping mạng")
local ramText = makeStat(238, "Bộ nhớ")

local SO_COT = 40 -- mỗi cột là 0.5 giây
local graph = makeFrame(home, UDim2.fromOffset(0, 72), UDim2.new(1, 0, 0, 58), THE)
local bars, history = {}, {}
for i = 1, SO_COT do
	local bar = makeFrame(graph, UDim2.new((i - 1) / SO_COT, 1, 1, -4), UDim2.new(1 / SO_COT, -2, 0, 2))
	bar.AnchorPoint = Vector2.new(0, 1)
	bar.BackgroundTransparency = 0
	bar.BackgroundColor3 = CHU_MO
	bars[i] = bar
	history[i] = 0
end
makeText(home, "FPS trong 20 giây qua", 11, CHU_MO, UDim2.fromOffset(2, 133), UDim2.fromOffset(130, 14))
makeText(home, "Mở 120 FPS: Cài đặt Roblox", 11, MAU_VANG, UDim2.fromOffset(140, 133), UDim2.new(1, -140, 0, 14))

local basicButton = makeButton(home, "⚡ Bật cơ bản", 0)
basicButton.Position = UDim2.fromOffset(0, 150)
basicButton.Size = UDim2.new(0.5, -4, 0, 40)

local ultraButton = makeButton(home, "🚀 ULTRA", 0)
ultraButton.Position = UDim2.new(0.5, 4, 0, 150)
ultraButton.Size = UDim2.new(0.5, -4, 0, 40)

local superButton = makeButton(home, "🔥 SUPER ULTRA", 0)
superButton.Position = UDim2.fromOffset(0, 196)
superButton.Size = UDim2.new(1, 0, 0, 40)

-- ===== KÉO THẢ, MỞ / ĐÓNG =====
local dragInput, dragStart, startPos
local moved = false
local bubblePos = holder.Position

local function moveTo(x, y)
	local screen = gui.AbsoluteSize
	local w, h = 58, 58
	if panel.Visible then
		w, h = PANEL_W * panelScale.Scale, PANEL_H * panelScale.Scale
	end
	holder.Position = UDim2.fromOffset(
		math.clamp(x, 0, math.max(0, screen.X - w)),
		math.clamp(y, 0, math.max(0, screen.Y - h))
	)
end

-- thu nhỏ bảng nếu màn hình bé, và không cho lọt ra ngoài
local function keepOnScreen()
	local screen = gui.AbsoluteSize
	panelScale.Scale = math.clamp(math.min((screen.X - 16) / PANEL_W, (screen.Y - 16) / PANEL_H), 0.5, 1)
	local pos = holder.AbsolutePosition - gui.AbsolutePosition
	moveTo(pos.X, pos.Y)
end

local function setOpen(open)
	if open then bubblePos = holder.Position end
	panel.Visible = open
	fpsButton.Visible = not open
	if open then
		keepOnScreen()
	else
		holder.Position = bubblePos
	end
end

local function startDrag(input)
	if dragInput then return end
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		dragInput = input
		dragStart = input.Position
		startPos = holder.AbsolutePosition - gui.AbsolutePosition
		moved = false
	end
end

fpsButton.InputBegan:Connect(startDrag)
header.InputBegan:Connect(startDrag)

UserInputService.InputChanged:Connect(function(input)
	if not dragInput then return end
	local isMouse = dragInput.UserInputType == Enum.UserInputType.MouseButton1
		and input.UserInputType == Enum.UserInputType.MouseMovement
	if input ~= dragInput and not isMouse then return end
	local delta = input.Position - dragStart
	if delta.Magnitude > 8 then moved = true end
	if moved then
		moveTo(startPos.X + delta.X, startPos.Y + delta.Y)
	end
end)

UserInputService.InputEnded:Connect(function(input)
	if input == dragInput or input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragInput = nil
	end
end)

fpsButton.Activated:Connect(function()
	if not moved then setOpen(true) end -- vừa kéo xong thì không mở
end)
closeButton.Activated:Connect(function()
	setOpen(false)
end)
gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(keepOnScreen)

-- ===== BẬT / TẮT CHỨC NĂNG =====
local mode = nil -- nút lớn đang chọn: nil, "ultra" hoặc "super"

-- ULTRA và SUPER ULTRA sáng riêng: bấm nút nào thì chỉ nút đó hiện "đang bật"
local function paintModes()
	local xanh = Color3.fromRGB(36, 140, 92)
	ultraButton.Text = mode == "ultra" and "✅ ULTRA đang bật" or "🚀 ULTRA"
	ultraButton.BackgroundColor3 = mode == "ultra" and xanh or CAM
	superButton.Text = mode == "super" and "✅ SUPER ULTRA đang bật" or "🔥 SUPER ULTRA"
	superButton.BackgroundColor3 = mode == "super" and xanh or DO_SUPER
end

local function refreshTabs()
	for i, nav in navs do
		local count = 0
		for _, g in GROUPS do
			if g.on and not g.master and g.level == i - 1 then count += 1 end
		end
		nav.Text = TEN_THE[i] .. (count > 0 and " (" .. count .. ")" or "")
		nav.BackgroundColor3 = i == currentTab and TIM or THE
		pages[i].Visible = i == currentTab
	end
end

-- true khi mọi chức năng cơ bản đang bật
local function basicOn()
	for _, g in GROUPS do
		if g.level == 1 and not g.on then return false end
	end
	return true
end

local function paint(g)
	if not g.master then
		g.button.BackgroundColor3 = g.on and TIM or THE
		g.label.Text = (g.on and "✓ " or "") .. g.name
		g.desc.TextColor3 = g.on and CHU or CHU_MO
	end
	refreshTabs()

	local on = basicOn() and not GROUPS[1].on -- GROUPS[1] là ULTRA
	basicButton.Text = on and "✅ Cơ bản đang bật" or "⚡ Bật cơ bản"
	basicButton.BackgroundColor3 = on and Color3.fromRGB(36, 140, 92) or THE
end

-- bật/tắt một hoặc nhiều chức năng, chỉ quét map MỘT lần để không bị khựng
local function setGroups(targets, on)
	local changed = {}
	for _, g in targets do
		if g.on ~= on then
			g.on = on
			g.token += 1
			paint(g)
			if g.loop then g.parts, g.seen = {}, {} end
			if g.toggled then g.toggled(on) end
			if g.apply then
				table.insert(changed, { group = g, token = g.token })
			end
		end
	end
	if #changed == 0 then return end

	task.spawn(function()
		local count = 0
		local function pause()
			count += 1
			if count % BATCH == 0 then task.wait() end
		end

		if on then
			local objects = workspace:GetDescendants()
			for _, v in Lighting:GetDescendants() do
				table.insert(objects, v)
			end
			table.insert(objects, Lighting)
			local worldCount = #objects
			for _, v in playerGui:GetDescendants() do
				table.insert(objects, v)
			end

			for i, obj in objects do
				for _, c in changed do
					if c.group.token == c.token and (i <= worldCount or c.group.ui) then
						pcall(c.group.apply, c.group, obj)
					end
				end
				pause()
			end
			for _, c in changed do
				if c.group.loop and c.group.token == c.token then
					task.spawn(c.group.loop, c.group, c.token)
				end
			end
		else
			for _, c in changed do
				local objects = {}
				for obj in c.group.saved do
					table.insert(objects, obj)
				end
				for _, obj in objects do
					if c.group.token ~= c.token then break end
					pcall(restore, c.group, obj)
					pause()
				end
			end
		end
	end)
end

local function pick(maxLevel)
	local result = {}
	for _, g in GROUPS do
		if g.level <= maxLevel then table.insert(result, g) end
	end
	return result
end

-- phần chỉ SUPER ULTRA mới bật thêm (ngoài ULTRA)
local function superExtras()
	local result = {}
	for _, g in GROUPS do
		if g.super then table.insert(result, g) end
	end
	return result
end

local MO_TA = {
	["Tắt hiệu ứng"] = "Khói, lửa, hạt, tia sáng",
	["Giảm ánh sáng"] = "Bỏ bóng đổ, mây, hậu kỳ",
	["Đồ họa đơn giản"] = "Nhựa trơn, bỏ hình dán",
	["Bỏ bầu trời tùy chỉnh"] = "Dùng bầu trời mặc định",
	["Ẩn phụ kiện người khác"] = "Tóc, mũ, cánh...",
	["Ẩn chữ nổi & tên"] = "Bảng tên trên đầu",
	["Tắt đèn"] = "Các đèn trong map",
	["Tắt viền sáng"] = "Viền quanh vật và người",
	["Xóa vân PBR"] = "Vân chi tiết trên mesh",
	["Chặn hạt bắn theo đợt"] = "Cả hiệu ứng dùng Emit()",
	["Ẩn phụ kiện của mình"] = "Tóc, mũ, cánh của bạn",
	["Ẩn vật ở xa"] = "Theo tầm nhìn ở trên",
	["Ẩn người & NPC ở xa"] = "Theo tầm nhìn ở trên",
	["Bỏ quần áo người khác"] = "Cả NPC và quần áo 3D",
	["Ẩn chi tiết nhỏ"] = "Vật bé dưới 3 stud",
	["Tắt bảng & video"] = "Biển quảng cáo, màn hình",
	["Đơn giản người & NPC"] = "Vẫn thấy, chỉ bỏ vân",
	["Ẩn lá, cỏ, hoa"] = "Đồ trang trí đi xuyên được",
	["Ẩn người chơi khác"] = "Tàng hình, vẫn va chạm được",
	["Tắt khung 3D trong UI"] = "Có thể mất hình đồ trong túi",
	["Ẩn NPC"] = "Tàng hình mọi NPC",
	["Đứng hình người/NPC khác"] = "Dừng hoạt ảnh",
	["Ẩn kính & vật trong mờ"] = "Coi chừng đụng tường kính",
	["Ẩn đồ đi xuyên được"] = "Có thể mất vật phẩm",
	["Thu hẹp góc nhìn"] = "Thấy ít hơn, vẽ ít hơn",
	["Treo máy (AFK)"] = "Nhìn lên trời, khỏi vẽ map",
	["Ẩn hiệu ứng chiêu"] = "Thư mục Effects, FX, VFX",
	["Tầm nhìn tự động"] = "FPS thấp thì nhìn gần lại",
	["Tự bật khi FPS thấp"] = "Dưới 30 FPS thì bật Cơ bản",
}

local function makeToggle(g, order)
	local tile = makeButton(grids[g.level], "", order)
	g.label = makeText(tile, g.name, 12, CHU, UDim2.fromOffset(8, 7), UDim2.new(1, -14, 0, 30), Enum.Font.GothamBold)
	g.desc = makeText(tile, MO_TA[g.name] or "", 11, CHU_MO, UDim2.fromOffset(8, 38), UDim2.new(1, -14, 0, 26))
	g.button = tile
end

for i, g in GROUPS do
	g.on, g.token = false, 0
	g.saved = {}
	if g.master then
		g.button = g.super and superButton or ultraButton
	else
		makeToggle(g, i)
	end
	paint(g)
	g.button.Activated:Connect(function()
		if g.master and g.super then
			local targets = pick(2)
			for _, extra in superExtras() do
				table.insert(targets, extra)
			end
			local turnOn = mode ~= "super"
			mode = turnOn and "super" or nil
			setGroups(targets, turnOn)
			paintModes()
		elseif g.master then
			if mode == "ultra" then
				mode = nil
				setGroups(pick(2), false)
			else
				if mode == "super" then
					setGroups(superExtras(), false) -- tắt phần riêng của SUPER
				end
				mode = "ultra"
				setGroups(pick(2), true)
			end
			paintModes()
		elseif g.needs and not g.on then
			setGroups({ g.needs, g }, true)
		else
			setGroups({ g }, not g.on)
		end
	end)
end
paintModes()

basicButton.Activated:Connect(function()
	if GROUPS[1].on then
		-- đang ULTRA / SUPER: chuyển về cơ bản, tắt phần mạnh
		local strong = {}
		for _, g in GROUPS do
			if g.level == 2 or (superGroup.on and g.super) then table.insert(strong, g) end
		end
		mode = nil
		setGroups(strong, false)
		setGroups(pick(1), true)
		paintModes()
	else
		setGroups(pick(1), not basicOn()) -- bấm lần nữa để tắt
	end
end)
offButton.Activated:Connect(function()
	mode = nil
	setGroups(GROUPS, false)
	paintModes()
end)
for i, nav in navs do
	nav.Activated:Connect(function()
		currentTab = i
		refreshTabs()
	end)
end

-- vật mới xuất hiện trong game cũng được xử lý
local function applyNew(obj)
	local isUi = obj:IsDescendantOf(playerGui)
	for _, g in GROUPS do
		if g.on and g.apply and (g.ui or not isUi) then
			pcall(g.apply, g, obj)
		end
	end
end

local function onAdded(obj)
	for _, g in GROUPS do
		if g.on and g.apply then
			task.defer(applyNew, obj)
			return
		end
	end
end
workspace.DescendantAdded:Connect(onAdded)
Lighting.DescendantAdded:Connect(onAdded)
playerGui.DescendantAdded:Connect(onAdded)

-- ===== ĐẾM FPS =====
local frames, last, fps = 0, os.clock(), 60
local tongFps, soMau = 0, 0 -- mẫu cho "Tầm nhìn tự động"

local function tierColor(value)
	if value < FPS_THAP then
		return MAU_DO
	elseif value < FPS_CAO then
		return MAU_VANG
	end
	return MAU_XANH
end

local function showStats()
	local ping = math.floor(player:GetNetworkPing() * 1000 + 0.5)
	local ok, ram = pcall(Stats.GetTotalMemoryUsageMb, Stats)
	local ramMb = ok and math.floor(ram) .. " MB" or "?"
	info.Text = fps .. " FPS    " .. ping .. " ms    " .. ramMb
	pingText.Text = ping .. " ms"
	ramText.Text = ramMb

	local top = 60
	for _, value in history do
		top = math.max(top, value)
	end
	for i, bar in bars do
		local value = history[i]
		bar.Size = UDim2.new(1 / SO_COT, -2, 0, math.max(2, 50 * value / top))
		bar.BackgroundColor3 = value == 0 and CHU_MO or tierColor(value)
	end
end

RunService.RenderStepped:Connect(function()
	frames += 1
	local now = os.clock()
	if now - last >= 0.5 then
		fps = math.floor(frames / (now - last) + 0.5)
		frames, last = 0, now
		table.remove(history, 1)
		table.insert(history, fps)
		fpsButton.Text = fps .. "\nFPS"
		bigFps.Text = tostring(fps)
		if panel.Visible then showStats() end

		if autoGroup.on and not autoDone then
			lowCount = fps < FPS_TU_DONG and lowCount + 1 or 0
			if lowCount >= 10 then -- thấp liên tục khoảng 5 giây
				autoDone = true
				setGroups(pick(1), true)
			end
		end
		if rangeGroup.on and farParts.on and not afk then
			tongFps += fps
			soMau += 1
			if soMau >= 8 then -- xét lại mỗi khoảng 4 giây
				local trungBinh = tongFps / soMau
				local i = table.find(TAM_NHIN, khoangCach) or 3
				if trungBinh < 35 and TAM_NHIN[i + 1] then
					setDistance(TAM_NHIN[i + 1]) -- nhìn gần lại
				elseif trungBinh > 55 and i > 1 then
					setDistance(TAM_NHIN[i - 1]) -- nhìn xa ra
				end
				tongFps, soMau = 0, 0
			end
		end
		if afk then
			workspace.CurrentCamera.CameraType = Enum.CameraType.Scriptable
			workspace.CurrentCamera.CFrame = AFK_CFRAME
		end
	end

	-- từ FPS_CAO trở lên: cầu vồng
	local color = fps < FPS_CAO and tierColor(fps) or Color3.fromHSV((now * 0.3) % 1, 0.8, 1)
	fpsButton.TextColor3 = color
	stroke.Color = color
	glow.Color = color
	bigFps.TextColor3 = color
end)
