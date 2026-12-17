
-- JACKAL ANIMAL HUB
-- UI TEMPLATE

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "JACKAL"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local blue = Color3.fromRGB(0, 170, 255)
local dark = Color3.fromRGB(9, 12, 19)
local panel = Color3.fromRGB(20, 26, 37)

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromOffset(330, 410)
main.Position = UDim2.new(.5, -165, .5, -205)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)

local outline = Instance.new("UIStroke", main)
outline.Color = blue
outline.Thickness = 2

local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, -50, 0, 48)
title.Position = UDim2.fromOffset(12, 0)
title.BackgroundTransparency = 1
title.Text = "JACKAL | ANIMAL HUB"
title.TextColor3 = blue
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextXAlignment = Enum.TextXAlignment.Left

local close = Instance.new("TextButton", main)
close.Size = UDim2.fromOffset(34, 32)
close.Position = UDim2.new(1, -43, 0, 8)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(150, 35, 50)
Instance.new("UICorner", close)

local list = Instance.new("ScrollingFrame", main)
list.Size = UDim2.new(1, -20, 1, -65)
list.Position = UDim2.fromOffset(10, 55)
list.BackgroundColor3 = panel
list.BorderSizePixel = 0
list.ScrollBarThickness = 3
list.AutomaticCanvasSize = Enum.AutomaticSize.Y
list.CanvasSize = UDim2.new()

Instance.new("UICorner", list)

local layout = Instance.new("UIListLayout", list)
layout.Padding = UDim.new(0, 8)

local padding = Instance.new("UIPadding", list)
padding.PaddingTop = UDim.new(0, 10)
padding.PaddingLeft = UDim.new(0, 10)
padding.PaddingRight = UDim.new(0, 10)

local function button(text, callback)
    local b = Instance.new("TextButton", list)
    b.Size = UDim2.new(1, -4, 0, 40)
    b.BackgroundColor3 = Color3.fromRGB(30, 39, 54)
    b.Text = text
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamSemibold
    b.TextSize = 13
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)

    b.MouseButton1Click:Connect(function()
        callback(b)
    end)
end

local function heading(text)
    local h = Instance.new("TextLabel", list)
    h.Size = UDim2.new(1, -4, 0, 28)
    h.BackgroundTransparency = 1
    h.Text = text
    h.TextColor3 = blue
    h.Font = Enum.Font.GothamBold
    h.TextSize = 13
    h.TextXAlignment = Enum.TextXAlignment.Left
end

local animals = {"Deer", "Bear", "Rabbit", "Wolf"}
local selected = 1
local range = 50

heading("ANIMAL SELECTION")

button("Animal: Deer", function(b)
    selected = selected % #animals + 1
    b.Text = "Animal: " .. animals[selected]
end)

button("Selected target: Deer", function(b)
    b.Text = "Selected target: " .. animals[selected]
end)

heading("RANGE DISPLAY")

button("Display range: 50", function(b)
    range = range + 10
    if range > 200 then range = 10 end
    b.Text = "Display range: " .. range
end)

heading("VISUAL SETTINGS")

button("Toggle blue outline", function()
    outline.Enabled = not outline.Enabled
end)

button("Toggle dark theme", function()
    main.BackgroundColor3 =
        main.BackgroundColor3 == dark and panel or dark
end)

button("Hide menu", function()
    main.Visible = false
end)

close.MouseButton1Click:Connect(function()
    main.Visible = false
end)

local reopen = Instance.new("TextButton", gui)
reopen.Size = UDim2.fromOffset(95, 38)
reopen.Position = UDim2.new(0, 12, .5, 0)
reopen.Text = "JACKAL"
reopen.TextColor3 = blue
reopen.BackgroundColor3 = dark
reopen.Font = Enum.Font.GothamBold
Instance.new("UICorner", reopen)

reopen.MouseButton1Click:Connect(function()
    main.Visible = true
end)
