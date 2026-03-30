-- ============================================================
-- INTERFACE X-GEN V6
-- ============================================================
local XGenUI = Instance.new("ScreenGui")
XGenUI.Name = "XGenCombat_V1"; XGenUI.ResetOnSpawn = false; XGenUI.IgnoreGuiInset = true
pcall(function() XGenUI.Parent = game:GetService("CoreGui") end)
if not XGenUI.Parent then XGenUI.Parent = game:GetService("Players").LocalPlayer:WaitForChild("PlayerGui") end

local function MakeDraggable(obj, handle, isMenu)
    local dragging, dragStart, startPos
    handle.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; dragStart = game:GetService("UserInputService"):GetMouseLocation(); startPos = obj.Position
        end
    end)
    game:GetService("UserInputService").InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local delta = game:GetService("UserInputService"):GetMouseLocation() - dragStart
            local scale = isMenu and getgenv().UIScaleValue or 1
            obj.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + (delta.X / scale), startPos.Y.Scale, startPos.Y.Offset + (delta.Y / scale))
        end
    end)
    game:GetService("UserInputService").InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then dragging = false end
    end)
end

local function AddCorner(parent, radius) local c = Instance.new("UICorner", parent); c.CornerRadius = UDim.new(0, radius or 8); return c end
local function AddStroke(parent, color, thickness) local s = Instance.new("UIStroke", parent); s.Color = color or _G.Settings.Colors.Border; s.Thickness = thickness or 1; return s end
local function AddPadding(parent, top, bottom, left, right) local p = Instance.new("UIPadding", parent); p.PaddingTop = UDim.new(0, top or 6); p.PaddingBottom = UDim.new(0, bottom or 6); p.PaddingLeft = UDim.new(0, left or 8); p.PaddingRight = UDim.new(0, right or 8); return p end

local OpenBtn = Instance.new("TextButton", XGenUI)
OpenBtn.Size = UDim2.new(0, 110, 0, 34); OpenBtn.Position = UDim2.new(0, 16, 0, 16); OpenBtn.BackgroundColor3 = _G.Settings.Colors.Panel; OpenBtn.Text = "✦  X-GEN"; OpenBtn.TextColor3 = _G.Settings.Colors.Accent; OpenBtn.Font = Enum.Font.GothamBold; OpenBtn.TextSize = 13; OpenBtn.Visible = false
AddCorner(OpenBtn, 8); AddStroke(OpenBtn, _G.Settings.Colors.Accent, 1.5); MakeDraggable(OpenBtn, OpenBtn, false)

local Main = Instance.new("Frame", XGenUI)
Main.Size = UDim2.new(0, 310, 0, 500); Main.Position = UDim2.new(0.5, -155, 0.5, -250); Main.BackgroundColor3 = _G.Settings.Colors.Background; Main.BorderSizePixel = 0
AddCorner(Main, 12); AddStroke(Main, _G.Settings.Colors.Border, 1)
local UIScale = Instance.new("UIScale", Main); UIScale.Scale = getgenv().UIScaleValue
MakeDraggable(Main, Main, true)

local Header = Instance.new("Frame", Main)
Header.Size = UDim2.new(1, 0, 0, 58); Header.BackgroundColor3 = _G.Settings.Colors.Panel; Header.BorderSizePixel = 0
AddCorner(Header, 12); MakeDraggable(Main, Header, true)

local LogoLabel = Instance.new("TextLabel", Header)
LogoLabel.Size = UDim2.new(0, 36, 0, 36); LogoLabel.Position = UDim2.new(0, 12, 0.5, -18); LogoLabel.BackgroundColor3 = _G.Settings.Colors.AccentDim; LogoLabel.Text = "✦"; LogoLabel.TextColor3 = _G.Settings.Colors.AccentGlow; LogoLabel.Font = Enum.Font.GothamBold; LogoLabel.TextSize = 18; AddCorner(LogoLabel, 8)

local TitleLabel = Instance.new("TextLabel", Header)
TitleLabel.Size = UDim2.new(0, 160, 0, 20); TitleLabel.Position = UDim2.new(0, 56, 0, 10); TitleLabel.BackgroundTransparency = 1; TitleLabel.Text = "X-GEN PRO"; TitleLabel.TextColor3 = _G.Settings.Colors.TextPrimary; TitleLabel.Font = Enum.Font.GothamBold; TitleLabel.TextSize = 15; TitleLabel.TextXAlignment = Enum.TextXAlignment.Left

local MinBtn = Instance.new("TextButton", Header)
MinBtn.Size = UDim2.new(0, 28, 0, 28); MinBtn.Position = UDim2.new(1, -40, 0.5, -14); MinBtn.BackgroundColor3 = _G.Settings.Colors.Card; MinBtn.Text = "—"; MinBtn.TextColor3 = _G.Settings.Colors.TextSecond; MinBtn.Font = Enum.Font.GothamBold; MinBtn.TextSize = 13; AddCorner(MinBtn, 6)

local TabBar = Instance.new("Frame", Main)
TabBar.Size = UDim2.new(1, -20, 0, 32); TabBar.Position = UDim2.new(0, 10, 0, 64); TabBar.BackgroundColor3 = _G.Settings.Colors.Panel; AddCorner(TabBar, 8)
local TabLayout = Instance.new("UIListLayout", TabBar); TabLayout.FillDirection = Enum.FillDirection.Horizontal; TabLayout.SortOrder = Enum.SortOrder.LayoutOrder; TabLayout.Padding = UDim.new(0, 2); AddPadding(TabBar, 4, 4, 4, 4)

local Tabs, TabContents, ActiveTab = {}, {}, nil
local tabNames = {"COMBAT", "ESP", "SETTINGS"}

local function SetActiveTab(name)
    ActiveTab = name
    for tName, btn in pairs(Tabs) do btn.BackgroundColor3 = (tName == name and _G.Settings.Colors.Accent or _G.Settings.Colors.TabInactive); btn.TextColor3 = (tName == name and _G.Settings.Colors.White or _G.Settings.Colors.TextSecond) end
    for tName, frame in pairs(TabContents) do frame.Visible = (tName == name) end
end

for i, tabName in ipairs(tabNames) do
    local TabBtn = Instance.new("TextButton", TabBar)
    TabBtn.Size = UDim2.new(1/3, -3, 1, 0); TabBtn.BackgroundColor3 = _G.Settings.Colors.TabInactive; TabBtn.Text = tabName; TabBtn.TextColor3 = _G.Settings.Colors.TextSecond; TabBtn.Font = Enum.Font.GothamBold; TabBtn.TextSize = 10; TabBtn.LayoutOrder = i; AddCorner(TabBtn, 6)
    Tabs[tabName] = TabBtn; TabBtn.MouseButton1Click:Connect(function() SetActiveTab(tabName) end)
    local ContentFrame = Instance.new("ScrollingFrame", Main)
    ContentFrame.Size = UDim2.new(1, -20, 1, -112); ContentFrame.Position = UDim2.new(0, 10, 0, 104); ContentFrame.BackgroundTransparency = 1; ContentFrame.ScrollBarThickness = 3; ContentFrame.ScrollBarImageColor3 = _G.Settings.Colors.Accent; ContentFrame.CanvasSize = UDim2.new(0, 0, 0, 0); ContentFrame.AutomaticCanvasSize = Enum.AutomaticSize.Y; ContentFrame.Visible = false
    local ListLayout = Instance.new("UIListLayout", ContentFrame); ListLayout.Padding = UDim.new(0, 6); ListLayout.SortOrder = Enum.SortOrder.LayoutOrder; ListLayout.HorizontalAlignment = Enum.HorizontalAlignment.Center
    TabContents[tabName] = ContentFrame
end

local function AddSectionLabel(parent, text)
    local Wrapper = Instance.new("Frame", parent); Wrapper.Size = UDim2.new(1, 0, 0, 24); Wrapper.BackgroundTransparency = 1
    local Lbl = Instance.new("TextLabel", Wrapper); Lbl.Size = UDim2.new(1, 0, 1, 0); Lbl.BackgroundTransparency = 1; Lbl.Text = text; Lbl.TextColor3 = _G.Settings.Colors.TextMuted; Lbl.Font = Enum.Font.GothamBold; Lbl.TextSize = 9; Lbl.TextXAlignment = Enum.TextXAlignment.Center
    return Wrapper
end

local function AddXGenToggle(name, var, desc)
    local tabTarget = TabContents["COMBAT"]
    if string.find(name, "ESP") or name == "ICE WHITE ESP" then tabTarget = TabContents["ESP"] end
    if name == "WALL CHECK" or name == "AUTO TEAMCHECK" or name == "FPS UNLOCKER" then tabTarget = TabContents["SETTINGS"] end
    local Card = Instance.new("Frame", tabTarget); Card.Size = UDim2.new(1, 0, 0, 54); Card.BackgroundColor3 = _G.Settings.Colors.Card; AddCorner(Card, 8)
    local Pill = Instance.new("Frame", Card); Pill.Size = UDim2.new(0, 36, 0, 18); Pill.Position = UDim2.new(1, -46, 0.5, -9); Pill.BackgroundColor3 = getgenv()[var] and _G.Settings.Colors.Green or _G.Settings.Colors.SliderBG; AddCorner(Pill, 9)
    local PillDot = Instance.new("Frame", Pill); PillDot.Size = UDim2.new(0, 12, 0, 12); PillDot.Position = getgenv()[var] and UDim2.new(1, -15, 0.5, -6) or UDim2.new(0, 3, 0.5, -6); PillDot.BackgroundColor3 = _G.Settings.Colors.White; AddCorner(PillDot, 6)
    local NameLabel = Instance.new("TextLabel", Card); NameLabel.Size = UDim2.new(1, -60, 0, 22); NameLabel.Position = UDim2.new(0, 12, 0, 8); NameLabel.BackgroundTransparency = 1; NameLabel.Text = name; NameLabel.TextColor3 = _G.Settings.Colors.TextPrimary; NameLabel.Font = Enum.Font.GothamBold; NameLabel.TextSize = 12; NameLabel.TextXAlignment = Enum.TextXAlignment.Left
    local HitBtn = Instance.new("TextButton", Card); HitBtn.Size = UDim2.new(1, 0, 1, 0); HitBtn.BackgroundTransparency = 1; HitBtn.Text = ""; HitBtn.ZIndex = 5
    HitBtn.MouseButton1Click:Connect(function()
        getgenv()[var] = not getgenv()[var]; local active = getgenv()[var]
        game:GetService("TweenService"):Create(Pill, TweenInfo.new(0.18), {BackgroundColor3 = active and _G.Settings.Colors.Green or _G.Settings.Colors.SliderBG}):Play()
        game:GetService("TweenService"):Create(PillDot, TweenInfo.new(0.18), {Position = active and UDim2.new(1, -15, 0.5, -6) or UDim2.new(0, 3, 0.5, -6)}):Play()
        if var == "TeamCheck" then _G.Combat.AutoDetectAllies() end
        if var == "Invisibility_Enabled" then _G.Combat.toggleInvisibility() end
    end)
end

local function AddXGenSlider(name, var, min, max, isFloat, callback)
    local tabTarget = TabContents["SETTINGS"]
    if name == "HITBOX SIZE" then tabTarget = TabContents["COMBAT"] end
    if name == "ESP DISTANCE" or name == "TEXT SIZE" then tabTarget = TabContents["ESP"] end
    local Card = Instance.new("Frame", tabTarget); Card.Size = UDim2.new(1, 0, 0, 60); Card.BackgroundColor3 = _G.Settings.Colors.Card; AddCorner(Card, 8)
    local ValLabel = Instance.new("TextLabel", Card); ValLabel.Size = UDim2.new(0.3, 0, 0, 18); ValLabel.Position = UDim2.new(0.7, 0, 0, 8); ValLabel.BackgroundTransparency = 1; ValLabel.Text = tostring(getgenv()[var]); ValLabel.TextColor3 = _G.Settings.Colors.Accent; ValLabel.Font = Enum.Font.GothamBold; ValLabel.TextSize = 12; ValLabel.TextXAlignment = Enum.TextXAlignment.Right
    local Bar = Instance.new("Frame", Card); Bar.Size = UDim2.new(1, -24, 0, 4); Bar.Position = UDim2.new(0, 12, 0, 36); Bar.BackgroundColor3 = _G.Settings.Colors.SliderBG; AddCorner(Bar, 2)
    local Fill = Instance.new("Frame", Bar); Fill.Size = UDim2.new((getgenv()[var] - min) / (max - min), 0, 1, 0); Fill.BackgroundColor3 = _G.Settings.Colors.SliderFill; AddCorner(Fill, 2)
    local SliderBtn = Instance.new("TextButton", Bar); SliderBtn.Size = UDim2.new(1, 0, 1, 0); SliderBtn.BackgroundTransparency = 1; SliderBtn.Text = ""; SliderBtn.ZIndex = 5
    local dragging, startX
    SliderBtn.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true; startX = input.Position.X
        end
    end)
    game:GetService("UserInputService").InputChanged:Connect(function(input)
        if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
            local deltaX = input.Position.X - startX
            local newX = Fill.AbsoluteSize.X + deltaX
            local percent = math.clamp(newX / Bar.AbsoluteSize.X, 0, 1)
            local value = min + (max - min) * percent
            if not isFloat then value = math.floor(value) end
            getgenv()[var] = value
            ValLabel.Text = tostring(value)
            Fill.Size = UDim2.new(percent, 0, 1, 0)
            startX = input.Position.X
            if callback then callback(value) end
        end
    end)
    game:GetService("UserInputService").InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then dragging = false end
    end)
    local NameLabel = Instance.new("TextLabel", Card); NameLabel.Size = UDim2.new(1, -60, 0, 22); NameLabel.Position = UDim2.new(0, 12, 0, 8); NameLabel.BackgroundTransparency = 1; NameLabel.Text = name; NameLabel.TextColor3 = _G.Settings.Colors.TextPrimary; NameLabel.Font = Enum.Font.GothamBold; NameLabel.TextSize = 12; NameLabel.TextXAlignment = Enum.TextXAlignment.Left
end

-- Combat Toggles
AddSectionLabel(TabContents["COMBAT"], "COMBAT SETTINGS")
AddXGenToggle("HITBOX EXPANDER", "HBE_Enabled")
AddXGenToggle("MAGNET AURA", "Magnet_Enabled")
AddXGenToggle("QUANTUM AIM", "Quantum")
AddXGenToggle("INVISIBILITY", "Invisibility_Enabled")
AddXGenSlider("HITBOX SIZE", "HitboxSize", 2, 20, false)

-- ESP Toggles
AddSectionLabel(TabContents["ESP"], "ESP SETTINGS")
AddXGenToggle("ESP ATIVADO", "ESP_Enabled")
AddXGenToggle("ESP NOME", "ESP_Nome")
AddXGenToggle("ESP CORPO", "ESP_Corpo")
AddXGenToggle("ESP LINHA", "ESP_Linha")
AddXGenSlider("ESP DISTANCE", "ESP_MaxDistance", 50, 500, false)
AddXGenSlider("TEXT SIZE", "ESP_TextSize", 8, 24, false)

-- General Settings
AddSectionLabel(TabContents["SETTINGS"], "GENERAL SETTINGS")
AddXGenToggle("WALL CHECK", "WallCheck")
AddXGenToggle("AUTO TEAMCHECK", "TeamCheck")
AddXGenToggle("FPS UNLOCKER", "FPS_Active")
AddXGenSlider("FPS VALUE", "FPS_Value", 30, 240, false)
AddXGenSlider("UI SCALE", "UIScaleValue", 0.5, 1.5, true)

SetActiveTab("COMBAT")

OpenBtn.MouseButton1Click:Connect(function()
    Main.Visible = not Main.Visible
    OpenBtn.Visible = false
end)

MinBtn.MouseButton1Click:Connect(function()
    Main.Visible = false
    OpenBtn.Visible = true
end)

Main.Visible = true

return {
    XGenUI = XGenUI,
    MakeDraggable = MakeDraggable,
    AddCorner = AddCorner,
    AddStroke = AddStroke,
    AddPadding = AddPadding,
    SetActiveTab = SetActiveTab,
    AddSectionLabel = AddSectionLabel,
    AddXGenToggle = AddXGenToggle,
    AddXGenSlider = AddXGenSlider
}
