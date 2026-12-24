local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local LP = Players.LocalPlayer
local Cam = workspace.CurrentCamera

local Colors = {
	{N = "Vermelho", C = Color3.fromRGB(255, 50, 50)},
	{N = "Verde", C = Color3.fromRGB(0, 255, 120)},
	{N = "Azul", C = Color3.fromRGB(50, 150, 255)},
	{N = "Amarelo", C = Color3.fromRGB(255, 220, 50)},
	{N = "Roxo", C = Color3.fromRGB(180, 70, 255)},
	{N = "Branco", C = Color3.fromRGB(255, 255, 255)}
}

local Cfg = {Box = true, Line = true, Hitbox = false, Ghost = false, Size = 12, Col = 1, Min = false}

local Gui = Instance.new("ScreenGui", LP:WaitForChild("PlayerGui"))
Gui.Name = "DevESP_Pro"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true

local Folder = Instance.new("Folder", Gui)

local Main = Instance.new("Frame", Gui)
Main.Size = UDim2.new(0, 210, 0, 306)
Main.Position = UDim2.new(0.05, 0, 0.2, 0)
Main.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 8)

local Top = Instance.new("Frame", Main)
Top.Size = UDim2.new(1, 0, 0, 32)
Top.BackgroundColor3 = Color3.fromRGB(35, 35, 45)
Instance.new("UICorner", Top).CornerRadius = UDim.new(0, 8)

local Title = Instance.new("TextLabel", Top)
Title.Size = UDim2.new(1, -40, 1, 0)
Title.Position = UDim2.new(0, 10, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "ESP & Hitbox Pro"
Title.TextColor3 = Color3.new(1, 1, 1)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left

local MinBtn = Instance.new("TextButton", Top)
MinBtn.Size = UDim2.new(0, 28, 0, 28)
MinBtn.Position = UDim2.new(1, -30, 0, 2)
MinBtn.BackgroundTransparency = 1
MinBtn.Text = "-"
MinBtn.TextColor3 = Color3.new(1, 1, 1)
MinBtn.Font = Enum.Font.GothamBold
MinBtn.TextSize = 18

local Body = Instance.new("Frame", Main)
Body.Size = UDim2.new(1, 0, 1, -32)
Body.Position = UDim2.new(0, 0, 0, 32)
Body.BackgroundTransparency = 1

local function isEnemy(p)
	if p == LP then return false end
	if LP.Team ~= nil and p.Team ~= nil then
		return p.Team ~= LP.Team
	end
	if not LP.Neutral and not p.Neutral then
		return p.TeamColor ~= LP.TeamColor
	end
	return true
end

local function resetSingleHitbox(hrp)
	if hrp and hrp.Size ~= Vector3.new(2, 2, 1) then
		hrp.Size = Vector3.new(2, 2, 1)
		hrp.Transparency = 1
	end
end

local function resetHitboxes()
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LP and p.Character then
			resetSingleHitbox(p.Character:FindFirstChild("HumanoidRootPart"))
		end
	end
end

local function setGhostVisual(state)
	local char = LP.Character
	if not char then return end
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
			part.Transparency = state and 0.65 or 0
			if not state and (part.Name == "Torso" or part.Name == "UpperTorso" or part.Name == "Head") then
				part.CanCollide = true
			end
		elseif part:IsA("Decal") then
			part.Transparency = state and 0.65 or 0
		end
	end
end

local function addToggle(txt, y, state, cb)
	local b = Instance.new("TextButton", Body)
	b.Size = UDim2.new(0.9, 0, 0, 36)
	b.Position = UDim2.new(0.05, 0, 0, y)
	b.BackgroundColor3 = state and Color3.fromRGB(46, 160, 67) or Color3.fromRGB(60, 60, 70)
	b.Text = txt .. (state and ": ON" or ": OFF")
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamSemibold
	b.TextSize = 13
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	b.MouseButton1Click:Connect(function()
		state = not state
		b.BackgroundColor3 = state and Color3.fromRGB(46, 160, 67) or Color3.fromRGB(60, 60, 70)
		b.Text = txt .. (state and ": ON" or ": OFF")
		cb(state)
	end)
end

addToggle("ESP Box", 10, Cfg.Box, function(s) Cfg.Box = s end)
addToggle("ESP Linha", 54, Cfg.Line, function(s) Cfg.Line = s end)
addToggle("Hitbox", 98, Cfg.Hitbox, function(s) Cfg.Hitbox = s if not s then resetHitboxes() end end)

local Row = Instance.new("Frame", Body)
Row.Size = UDim2.new(0.9, 0, 0, 36)
Row.Position = UDim2.new(0.05, 0, 0, 142)
Row.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
Instance.new("UICorner", Row).CornerRadius = UDim.new(0, 6)

local SubBtn = Instance.new("TextButton", Row)
SubBtn.Size = UDim2.new(0, 36, 1, 0)
SubBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 68)
SubBtn.Text = "-"
SubBtn.TextColor3 = Color3.new(1, 1, 1)
SubBtn.Font = Enum.Font.GothamBold
SubBtn.TextSize = 16
Instance.new("UICorner", SubBtn).CornerRadius = UDim.new(0, 6)

local AddBtn = Instance.new("TextButton", Row)
AddBtn.Size = UDim2.new(0, 36, 1, 0)
AddBtn.Position = UDim2.new(1, -36, 0, 0)
AddBtn.BackgroundColor3 = Color3.fromRGB(55, 55, 68)
AddBtn.Text = "+"
AddBtn.TextColor3 = Color3.new(1, 1, 1)
AddBtn.Font = Enum.Font.GothamBold
AddBtn.TextSize = 16
Instance.new("UICorner", AddBtn).CornerRadius = UDim.new(0, 6)

local SzLbl = Instance.new("TextLabel", Row)
SzLbl.Size = UDim2.new(1, -72, 1, 0)
SzLbl.Position = UDim2.new(0, 36, 0, 0)
SzLbl.BackgroundTransparency = 1
SzLbl.Text = "Tamanho: " .. Cfg.Size
SzLbl.TextColor3 = Color3.new(1, 1, 1)
SzLbl.Font = Enum.Font.GothamSemibold
SzLbl.TextSize = 13

SubBtn.MouseButton1Click:Connect(function()
	Cfg.Size = math.max(4, Cfg.Size - 2)
	SzLbl.Text = "Tamanho: " .. Cfg.Size
end)

AddBtn.MouseButton1Click:Connect(function()
	Cfg.Size = math.min(50, Cfg.Size + 2)
	SzLbl.Text = "Tamanho: " .. Cfg.Size
end)

local ColBtn = Instance.new("TextButton", Body)
ColBtn.Size = UDim2.new(0.9, 0, 0, 36)
ColBtn.Position = UDim2.new(0.05, 0, 0, 186)
ColBtn.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
ColBtn.Text = "Cor: " .. Colors[Cfg.Col].N
ColBtn.TextColor3 = Colors[Cfg.Col].C
ColBtn.Font = Enum.Font.GothamBold
ColBtn.TextSize = 13
Instance.new("UICorner", ColBtn).CornerRadius = UDim.new(0, 6)

ColBtn.MouseButton1Click:Connect(function()
	Cfg.Col = (Cfg.Col % #Colors) + 1
	ColBtn.Text = "Cor: " .. Colors[Cfg.Col].N
	ColBtn.TextColor3 = Colors[Cfg.Col].C
end)

addToggle("Ghost", 230, Cfg.Ghost, function(s)
	Cfg.Ghost = s
	setGhostVisual(s)
end)

MinBtn.MouseButton1Click:Connect(function()
	Cfg.Min = not Cfg.Min
	Body.Visible = not Cfg.Min
	MinBtn.Text = Cfg.Min and "+" or "-"
	Main:TweenSize(Cfg.Min and UDim2.new(0, 210, 0, 32) or UDim2.new(0, 210, 0, 306), "Out", "Quad", 0.2, true)
end)

local drag, dInput, dStart, sPos
Top.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		drag, dStart, sPos = true, i.Position, Main.Position
		i.Changed:Connect(function() if i.UserInputState == Enum.UserInputState.End then drag = false end end)
	end
end)
Top.InputChanged:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then dInput = i end
end)
UIS.InputChanged:Connect(function(i)
	if i == dInput and drag then
		local d = i.Position - dStart
		Main.Position = UDim2.new(sPos.X.Scale, sPos.X.Offset + d.X, sPos.Y.Scale, sPos.Y.Offset + d.Y)
	end
end)

local Visuals = {}
local function addVis(p)
	if p == LP then return end
	local box = Instance.new("Frame", Folder)
	box.BackgroundTransparency = 1
	box.AnchorPoint = Vector2.new(0.5, 0.5)
	box.Visible = false
	local st = Instance.new("UIStroke", box)
	st.Color = Color3.fromRGB(0, 255, 120)
	st.Thickness = 2

	local line = Instance.new("Frame", Folder)
	line.BackgroundColor3 = Color3.fromRGB(0, 255, 120)
	line.BorderSizePixel = 0
	line.AnchorPoint = Vector2.new(0.5, 0.5)
	line.Visible = false

	Visuals[p] = {Box = box, Line = line}
end

for _, p in ipairs(Players:GetPlayers()) do addVis(p) end
Players.PlayerAdded:Connect(addVis)
Players.PlayerRemoving:Connect(function(p)
	if Visuals[p] then Visuals[p].Box:Destroy() Visuals[p].Line:Destroy() Visuals[p] = nil end
end)

RunService.Stepped:Connect(function()
	if Cfg.Ghost and LP.Character then
		for _, part in ipairs(LP.Character:GetDescendants()) do
			if part:IsA("BasePart") then
				part.CanCollide = false
			end
		end
	end
end)

RunService.RenderStepped:Connect(function()
	local vp = Cam.ViewportSize
	local orig = Vector2.new(vp.X / 2, vp.Y)
	local col = Colors[Cfg.Col].C

	for p, v in pairs(Visuals) do
		local c = p.Character
		local hrp = c and c:FindFirstChild("HumanoidRootPart")
		local hum = c and c:FindFirstChildOfClass("Humanoid")

		if hrp and hum and hum.Health > 0 and isEnemy(p) then
			if Cfg.Hitbox then
				hrp.Size = Vector3.new(Cfg.Size, Cfg.Size, Cfg.Size)
				hrp.Transparency = 0.75
				hrp.Color = col
				hrp.Material = Enum.Material.Neon
				hrp.CanCollide = false
			end

			local pos, on = Cam:WorldToViewportPoint(hrp.Position)
			if on and pos.Z > 0 then
				local top = Cam:WorldToViewportPoint(hrp.Position + Vector3.new(0, 3, 0))
				local bot = Cam:WorldToViewportPoint(hrp.Position - Vector3.new(0, 3.5, 0))
				local h = math.abs(top.Y - bot.Y)

				v.Box.Visible = Cfg.Box
				if Cfg.Box then
					v.Box.Size = UDim2.fromOffset(h * 0.6, h)
					v.Box.Position = UDim2.fromOffset(pos.X, pos.Y)
				end

				v.Line.Visible = Cfg.Line
				if Cfg.Line then
					local tgt = Vector2.new(pos.X, pos.Y)
					local mid = (orig + tgt) / 2
					v.Line.Size = UDim2.fromOffset((tgt - orig).Magnitude, 2)
					v.Line.Position = UDim2.fromOffset(mid.X, mid.Y)
					v.Line.Rotation = math.deg(math.atan2(tgt.Y - orig.Y, tgt.X - orig.X))
				end
			else
				v.Box.Visible, v.Line.Visible = false, false
			end
		else
			v.Box.Visible, v.Line.Visible = false, false
			if hrp then resetSingleHitbox(hrp) end
		end
	end
end)
