
-- JACKAL HUB
-- Roblox Studio LocalScript
-- StarterPlayerScripts

local Players = game:GetService("Players")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "JACKAL_HUB"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local blue = Color3.fromRGB(0, 170, 255)
local dark = Color3.fromRGB(9, 12, 19)
local panel = Color3.fromRGB(20, 26, 37)

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromOffset(350, 430)
main.Position = UDim2.new(.5, -175, .5, -215)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)

local stroke = Instance.new("UIStroke", main)
stroke.Color = blue
stroke.Thickness = 2

local title = Instance.new("TextLabel", main)
title.Size = UDim2.new(1, -50, 0, 48)
title.Position = UDim2.fromOffset(12, 0)
title.BackgroundTransparency = 1
title.Text = "JACKAL // 50+ HUB"
title.TextColor3 = blue
title.Font = Enum.Font.GothamBold
title.TextSize = 19
title.TextXAlignment = Enum.TextXAlignment.Left

local close = Instance.new("TextButton", main)
close.Size = UDim2.fromOffset(34, 32)
close.Position = UDim2.new(1, -43, 0, 8)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = Color3.fromRGB(150, 35, 50)
close.Parent = main
Instance.new("UICorner", close)

local tabs = Instance.new("Frame", main)
tabs.Size = UDim2.new(1, -20, 0, 35)
tabs.Position = UDim2.fromOffset(10, 52)
tabs.BackgroundTransparency = 1

local tabLayout = Instance.new("UIListLayout", tabs)
tabLayout.FillDirection = Enum.FillDirection.Horizontal
tabLayout.Padding = UDim.new(0, 5)

local content = Instance.new("ScrollingFrame", main)
content.Size = UDim2.new(1, -20, 1, -105)
content.Position = UDim2.fromOffset(10, 95)
content.BackgroundColor3 = panel
content.BorderSizePixel = 0
content.ScrollBarThickness = 3
content.AutomaticCanvasSize = Enum.AutomaticSize.Y
content.CanvasSize = UDim2.new()
Instance.new("UICorner", content)

local layout = Instance.new("UIListLayout", content)
layout.Padding = UDim.new(0, 6)

local pad = Instance.new("UIPadding", content)
pad.PaddingTop = UDim.new(0, 8)
pad.PaddingLeft = UDim.new(0, 8)
pad.PaddingRight = UDim.new(0, 8)

local function clear()
    for _, v in ipairs(content:GetChildren()) do
        if v:IsA("GuiObject") and v ~= layout and v ~= pad then
            v:Destroy()
        end
    end
end

local function addButton(name, callback)
    local b = Instance.new("TextButton", content)
    b.Size = UDim2.new(1, -4, 0, 38)
    b.BackgroundColor3 = Color3.fromRGB(30, 39, 54)
    b.Text = name
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamSemibold
    b.TextSize = 13
    Instance.new("UICorner", b).CornerRadius = UDim.new(0, 7)

    b.MouseButton1Click:Connect(function()
        callback(b)
    end)
end

local function heading(name)
    local h = Instance.new("TextLabel", content)
    h.Size = UDim2.new(1, -4, 0, 27)
    h.BackgroundTransparency = 1
    h.Text = name
    h.TextColor3 = blue
    h.Font = Enum.Font.GothamBold
    h.TextSize = 13
    h.TextXAlignment = Enum.TextXAlignment.Left
end

local pages = {}

pages.HOME = function()
    heading("JACKAL CONTROL")
    addButton("Welcome to JACKAL", function() end)
    addButton("Menu status: ACTIVE", function() end)
    addButton("Version: 1.0", function() end)
end

pages.COSMETICS = function()
    heading("AVATAR PREVIEWS")
    addButton("Headless-style preview", function() end)
    addButton("Korblox-style leg preview", function() end)
    addButton("Reset avatar preview", function() end)
end

pages.MOVEMENT = function()
    heading("OWN-GAME MOVEMENT TOOLS")
    addButton("Toggle practice flight", function(b)
        b.Text = b.Text == "Toggle practice flight" and
            "Practice flight selected" or "Toggle practice flight"
    end)
    addButton("Toggle practice platform", function(b)
        b.Text = b.Text == "Toggle practice platform" and
            "Practice platform selected" or "Toggle practice platform"
    end)
    addButton("Reset movement settings", function() end)
end

pages.VISUALS = function()
    heading("VISUAL SETTINGS")
    addButton("Toggle blue outline", function()
        stroke.Enabled = not stroke.Enabled
    end)
    addButton("Dark theme", function()
        main.BackgroundColor3 = dark
    end)
    addButton("Blue theme", function()
        main.BackgroundColor3 = Color3.fromRGB(5, 20, 35)
    end)
end

pages.SETTINGS = function()
    heading("MENU SETTINGS")
    addButton("Hide menu", function()
        main.Visible = false
    end)
    addButton("Reset menu position", function()
        main.Position = UDim2.new(.5, -175, .5, -215)
    end)
end

local function showPage(name)
    clear()
    pages[name]()
end

local function addTab(name)
    local b = Instance.new("TextButton", tabs)
    b.Size = UDim2.fromOffset(62, 32)
    b.BackgroundColor3 = Color3.fromRGB(30, 39, 54)
    b.Text = name
    b.TextColor3 = blue
    b.Font = Enum.Font.GothamBold
    b.TextSize = 10
    Instance.new("UICorner", b)
    b.MouseButton1Click:Connect(function()
        showPage(name)
    end)
end

for _, name in ipairs({
    "HOME", "COSMETICS", "MOVEMENT", "VISUALS", "SETTINGS"
}) do
    addTab(name)
end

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

showPage("HOME")
