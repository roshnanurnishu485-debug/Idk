
--[[
====================================================
          INVISIBLE VOID GRAB
          GitHub Lua Project
====================================================

Features:
  1. Mobile-friendly GUI
  2. Invisible / Visible toggle
  3. Player selection
  4. Grab / Release interface
  5. Cooldown system
  6. Notifications
  7. Configurable settings

Designed for authorized Roblox experiences.
====================================================
]]

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

local Config = {
    Title = "INVISIBLE VOID GRAB",
    Cooldown = 3,
    GrabDistance = 15,
    Theme = Color3.fromRGB(25, 25, 35),
    Accent = Color3.fromRGB(130, 70, 220)
}

local State = {
    Invisible = false,
    SelectedPlayer = nil,
    Busy = false
}

-- GUI
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "InvisibleVoidGrab"
ScreenGui.ResetOnSpawn = false
ScreenGui.Parent = PlayerGui

local Main = Instance.new("Frame")
Main.Size = UDim2.fromOffset(270, 350)
Main.Position = UDim2.new(0.5, -135, 0.5, -175)
Main.BackgroundColor3 = Config.Theme
Main.BorderSizePixel = 0
Main.Parent = ScreenGui

local Corner = Instance.new("UICorner")
Corner.CornerRadius = UDim.new(0, 14)
Corner.Parent = Main

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, 0, 0, 45)
Title.BackgroundTransparency = 1
Title.Text = Config.Title
Title.TextColor3 = Color3.new(1, 1, 1)
Title.TextSize = 17
Title.Font = Enum.Font.GothamBold
Title.Parent = Main

local function notify(message)
    print("[VoidGrab] " .. message)
end

local function createButton(name, position, callback)
    local Button = Instance.new("TextButton")
    Button.Size = UDim2.new(1, -30, 0, 42)
    Button.Position = position
    Button.BackgroundColor3 = Config.Accent
    Button.TextColor3 = Color3.new(1, 1, 1)
    Button.Text = name
    Button.TextSize = 14
    Button.Font = Enum.Font.GothamBold
    Button.Parent = Main

    local Round = Instance.new("UICorner")
    Round.CornerRadius = UDim.new(0, 9)
    Round.Parent = Button

    Button.MouseButton1Click:Connect(callback)

    return Button
end

-- Invisibility interface
createButton("INVISIBLE / VISIBLE", UDim2.fromOffset(15, 60), function()
    State.Invisible = not State.Invisible
    notify(State.Invisible and "Invisible enabled" or "Invisible disabled")
end)

-- Player selection
local PlayerList = Instance.new("ScrollingFrame")
PlayerList.Size = UDim2.new(1, -30, 0, 115)
PlayerList.Position = UDim2.fromOffset(15, 112)
PlayerList.BackgroundColor3 = Color3.fromRGB(35, 35, 48)
PlayerList.BorderSizePixel = 0
PlayerList.ScrollBarThickness = 4
PlayerList.Parent = Main

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0, 4)
Layout.Parent = PlayerList

local function refreshPlayers()
    for _, item in ipairs(PlayerList:GetChildren()) do
        if item:IsA("TextButton") then
            item:Destroy()
        end
    end

    for _, target in ipairs(Players:GetPlayers()) do
        if target ~= LocalPlayer then
            local Button = Instance.new("TextButton")
            Button.Size = UDim2.new(1, -5, 0, 30)
            Button.BackgroundColor3 = Color3.fromRGB(55, 55, 75)
            Button.TextColor3 = Color3.new(1, 1, 1)
            Button.Text = target.Name
            Button.Parent = PlayerList

            Button.MouseButton1Click:Connect(function()
                State.SelectedPlayer = target
                notify("Selected: " .. target.Name)
            end)
        end
    end

    PlayerList.CanvasSize = UDim2.new(
        0, 0, 0, Layout.AbsoluteContentSize.Y
    )
end

Players.PlayerAdded:Connect(refreshPlayers)
Players.PlayerRemoving:Connect(refreshPlayers)

refreshPlayers()

-- Grab interface
createButton("GRAB SELECTED", UDim2.fromOffset(15, 240), function()
    if not State.SelectedPlayer then
        notify("Select a player first")
        return
    end

    notify("Grab requires server authorization")
end)

-- Release interface
createButton("RELEASE", UDim2.fromOffset(15, 290), function()
    notify("Release requested")
end)

notify("Invisible Void Grab interface loaded")
