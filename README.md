
-- JACKAL UI
-- Roblox Studio LocalScript
-- Place inside StarterPlayerScripts

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local gui = Instance.new("ScreenGui")
gui.Name = "JACKAL"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local blue = Color3.fromRGB(0, 170, 255)
local dark = Color3.fromRGB(12, 15, 22)
local panel = Color3.fromRGB(20, 25, 35)

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(340, 390)
main.Position = UDim2.new(0.5, -170, 0.5, -195)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0
main.Parent = gui

local corner = Instance.new("UICorner", main)
corner.CornerRadius = UDim.new(0, 12)

local stroke = Instance.new("UIStroke", main)
stroke.Color = blue
stroke.Thickness = 2

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -55, 0, 48)
title.Position = UDim2.fromOffset(14, 0)
title.BackgroundTransparency = 1
title.Text = "JACKAL  //  CONTROL"
title.TextColor3 = blue
title.Font = Enum.Font.GothamBold
title.TextSize = 19
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = main

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(35, 32)
close.Position = UDim2.new(1, -43, 0, 8)
close.BackgroundColor3 = Color3.fromRGB(35, 45, 60)
close.Text = "×"
close.TextColor3 = blue
close.TextSize = 24
close.Font = Enum.Font.GothamBold
close.Parent = main
Instance.new("UICorner", close).CornerRadius = UDim.new(0, 8)

local tabs = Instance.new("Frame")
tabs.Size = UDim2.new(1, -20, 0, 38)
tabs.Position = UDim2.fromOffset(10, 52)
tabs.BackgroundTransparency = 1
tabs.Parent = main

local tabLayout = Instance.new("UIListLayout", tabs)
tabLayout.FillDirection = Enum.FillDirection.Horizontal
tabLayout.Padding = UDim.new(0, 6)

local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -20, 1, -105)
content.Position = UDim2.fromOffset(10, 96)
content.BackgroundColor3 = panel
content.BorderSizePixel = 0
content.ScrollBarThickness = 3
content.ScrollBarImageColor3 = blue
content.CanvasSize = UDim2.new()
content.AutomaticCanvasSize = Enum.AutomaticSize.Y
content.Parent = main
Instance.new("UICorner", content).CornerRadius = UDim.new(0, 8)

local layout = Instance.new("UIListLayout", content)
layout.Padding = UDim.new(0, 8)
layout.SortOrder = Enum.SortOrder.LayoutOrder

local padding = Instance.new("UIPadding", content)
padding.PaddingTop = UDim.new(0, 10)
padding.PaddingLeft = UDim.new(0, 10)
padding.PaddingRight = UDim.new(0, 10)

local pages = {}

local function makeButton(text, callback)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -4, 0, 42)
    button.BackgroundColor3 = Color3.fromRGB(29, 37, 50)
    button.Text = text
    button.TextColor3 = Color3.fromRGB(235, 245, 255)
    button.TextSize = 14
    button.Font = Enum.Font.GothamMedium
    button.Parent = content
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)

    button.MouseButton1Click:Connect(function()
        TweenService:Create(button, TweenInfo.new(0.12), {
            BackgroundColor3 = blue
        }):Play()
        task.wait(0.12)
        button.BackgroundColor3 = Color3.fromRGB(29, 37, 50)
        if callback then callback() end
    end)
    return button
end

local function clearPage()
    for _, child in ipairs(content:GetChildren()) do
        if child:IsA("GuiObject") and child ~= layout then
            child:Destroy()
        end
    end
end

local function showPage(name)
    clearPage()
    if pages[name] then pages[name]() end
end

local function addTab(name)
    local button = Instance.new("TextButton")
    button.Size = UDim2.fromOffset(96, 34)
    button.BackgroundColor3 = Color3.fromRGB(29, 37, 50)
    button.Text = name
    button.TextColor3 = blue
    button.Font = Enum.Font.GothamBold
    button.TextSize = 12
    button.Parent = tabs
    Instance.new("UICorner", button).CornerRadius = UDim.new(0, 7)
    button.MouseButton1Click:Connect(function()
        showPage(name)
    end)
end

pages.HOME = function()
    makeButton("Welcome to JACKAL")
    makeButton("Mobile-friendly interface")
    makeButton("Menu status: ACTIVE")
end

pages.VISUALS = function()
    makeButton("Toggle blue outline", function()
        stroke.Enabled = not stroke.Enabled
    end)
    makeButton("Change background", function()
        main.BackgroundColor3 =
            main.BackgroundColor3 == dark and
            Color3.fromRGB(25, 30, 45) or dark
    end)
end

pages.SETTINGS = function()
    makeButton("Hide menu", function()
        main.Visible = false
    end)
    makeButton("Reset menu position", function()
        main.Position = UDim2.new(0.5, -170, 0.5, -195)
    end)
end

addTab("HOME")
addTab("VISUALS")
addTab("SETTINGS")

close.MouseButton1Click:Connect(function()
    main.Visible = false
end)

-- Reopen button
local reopen = Instance.new("TextButton")
reopen.Size = UDim2.fromOffset(90, 38)
reopen.Position = UDim2.new(0, 12, 0.5, 0)
reopen.BackgroundColor3 = dark
reopen.Text = "JACKAL"
reopen.TextColor3 = blue
reopen.Font = Enum.Font.GothamBold
reopen.TextSize = 14
reopen.Parent = gui
Instance.new("UICorner", reopen).CornerRadius = UDim.new(0, 8)
Instance.new("UIStroke", reopen).Color = blue

reopen.MouseButton1Click:Connect(function()
    main.Visible = true
end)

-- Drag with mouse or touch
local dragging = false
local dragStart, startPosition

title.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPosition = main.Position
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (
        input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = input.Position - dragStart
        main.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
    or input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)

showPage("HOME")
