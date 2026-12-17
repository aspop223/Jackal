
--[[
    JACKAL MOBILE HUB
    Black + Neon Blue
    Mobile-friendly GUI
]]

local Players = game:GetService("Players")
local Lighting = game:GetService("Lighting")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "JACKAL"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local BLUE = Color3.fromRGB(0, 145, 255)
local DARK = Color3.fromRGB(10, 15, 25)

local main = Instance.new("Frame")
main.Size = UDim2.fromScale(0.85, 0.65)
main.Position = UDim2.fromScale(0.075, 0.17)
main.BackgroundColor3 = DARK
main.Active = true
main.Draggable = true
main.Parent = gui

Instance.new("UICorner", main).CornerRadius =
    UDim.new(0, 14)

local stroke = Instance.new("UIStroke", main)
stroke.Color = BLUE
stroke.Thickness = 2

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -50, 0, 48)
title.Position = UDim2.fromOffset(10, 0)
title.BackgroundTransparency = 1
title.Text = "JACKAL"
title.TextColor3 = BLUE
title.Font = Enum.Font.GothamBold
title.TextSize = 25
title.Parent = main

local close = Instance.new("TextButton")
close.Size = UDim2.fromOffset(38, 38)
close.Position = UDim2.new(1, -43, 0, 5)
close.Text = "X"
close.TextColor3 = Color3.new(1,1,1)
close.BackgroundColor3 = BLUE
close.Parent = main

local sidebar = Instance.new("Frame")
sidebar.Size = UDim2.new(0, 95, 1, -60)
sidebar.Position = UDim2.fromOffset(8, 52)
sidebar.BackgroundTransparency = 1
sidebar.Parent = main

local sideLayout = Instance.new("UIListLayout")
sideLayout.Padding = UDim.new(0, 8)
sideLayout.Parent = sidebar

local content = Instance.new("ScrollingFrame")
content.Size = UDim2.new(1, -120, 1, -65)
content.Position = UDim2.fromOffset(110, 55)
content.BackgroundTransparency = 1
content.BorderSizePixel = 0
content.ScrollBarThickness = 3
content.Parent = main

local list = Instance.new("UIListLayout")
list.Padding = UDim.new(0, 8)
list.Parent = content

list:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    content.CanvasSize = UDim2.fromOffset(
        0, list.AbsoluteContentSize.Y + 10
    )
end)

local function clear()
    for _, item in ipairs(content:GetChildren()) do
        if item:IsA("TextButton") then
            item:Destroy()
        end
    end
end

local function addToggle(name, callback)
    local active = false

    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, -8, 0, 44)
    b.BackgroundColor3 = Color3.fromRGB(17, 35, 55)
    b.TextColor3 = Color3.new(1,1,1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = 14
    b.Text = name .. " [OFF]"
    b.Parent = content

    Instance.new("UICorner", b).CornerRadius =
        UDim.new(0, 8)

    b.Activated:Connect(function()
        active = not active
        b.Text = name .. (active and " [ON]" or " [OFF]")
        b.BackgroundColor3 = active and BLUE
            or Color3.fromRGB(17, 35, 55)

        if callback then
            callback(active)
        end
    end)
end

local function addTab(name, callback)
    local b = Instance.new("TextButton")
    b.Size = UDim2.new(1, 0, 0, 38)
    b.BackgroundColor3 = Color3.fromRGB(17, 35, 55)
    b.Text = name
    b.TextColor3 = Color3.new(1,1,1)
    b.TextSize = 12
    b.Font = Enum.Font.GothamBold
    b.Parent = sidebar

    Instance.new("UICorner", b).CornerRadius =
        UDim.new(0, 7)

    b.Activated:Connect(callback)
end

local function home()
    clear()

    addToggle("Blue Theme", function(on)
        stroke.Color = on and BLUE or Color3.new(1,1,1)
    end)

    addToggle("Walk Speed", function(on)
        local hum = player.Character and
            player.Character:FindFirstChildOfClass("Humanoid")
        if hum then hum.WalkSpeed = on and 24 or 16 end
    end)

    addToggle("Jump Boost", function(on)
        local hum = player.Character and
            player.Character:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.UseJumpPower = true
            hum.JumpPower = on and 65 or 50
        end
    end)
end

local function visuals()
    clear()

    addToggle("Bright Lighting", function(on)
        Lighting.Brightness = on and 3 or 1
    end)

    addToggle("Day Lighting", function(on)
        Lighting.ClockTime = on and 14 or 0
    end)
end

local function settings()
    clear()

    addToggle("Thicker Outline", function(on)
        stroke.Thickness = on and 4 or 2
    end)
end

addTab("HOME", home)
addTab("VISUALS", visuals)
addTab("SETTINGS", settings)

local reopen = Instance.new("TextButton")
reopen.Size = UDim2.fromOffset(55, 55)
reopen.Position = UDim2.new(0, 15, 0.5, 0)
reopen.BackgroundColor3 = BLUE
reopen.Text = "J"
reopen.TextSize = 25
reopen.TextColor3 = Color3.new(1,1,1)
reopen.Font = Enum.Font.GothamBold
reopen.Visible = false
reopen.Parent = gui

Instance.new("UICorner", reopen).CornerRadius =
    UDim.new(1, 0)

close.Activated:Connect(function()
    main.Visible = false
    reopen.Visible = true
end)

reopen.Activated:Connect(function()
    main.Visible = true
    reopen.Visible = false
end)

home()
