# frightautofriendopener

--// FRIGHT HUB | FINAL LEGIT SANDBOX EDITION
--// Fully Working UI + Utilities + Sandbox Brainrot Spawner

--================ SERVICES ================--
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local HttpService = game:GetService("HttpService")
local Lighting = game:GetService("Lighting")
local RunService = game:GetService("RunService")

local Player = Players.LocalPlayer
local PlayerGui = Player:WaitForChild("PlayerGui")
local Camera = workspace.CurrentCamera

--================ CONFIG =================--
local CONFIG_FILE = "FrightHub_Config.json"

local Config = {
    Theme = {255,60,60},
    Font = "Gotham",
    WalkSpeed = 16,
    JumpPower = 50,
    FOV = 70,
    FPSBoost = false
}

pcall(function()
    if isfile(CONFIG_FILE) then
        Config = HttpService:JSONDecode(readfile(CONFIG_FILE))
    end
end)

local function SaveConfig()
    pcall(function()
        writefile(CONFIG_FILE, HttpService:JSONEncode(Config))
    end)
end

--================ FONTS =================--
local Fonts = {
    Gotham = Enum.Font.Gotham,
    GothamBold = Enum.Font.GothamBold,
    SourceSans = Enum.Font.SourceSans,
    Arial = Enum.Font.Arial,
    Cartoon = Enum.Font.Cartoon
}

--================ GUI =================--
local gui = Instance.new("ScreenGui", PlayerGui)
gui.Name = "FrightHub"
gui.ResetOnSpawn = false

local accent = Color3.fromRGB(unpack(Config.Theme))

local main = Instance.new("Frame", gui)
main.Size = UDim2.fromScale(0.45,0.55)
main.Position = UDim2.fromScale(0.275,0.225)
main.BackgroundColor3 = Color3.fromRGB(18,18,18)
main.BorderSizePixel = 0
main.Active = true
main.Draggable = true
Instance.new("UICorner", main).CornerRadius = UDim.new(0,18)

-- Top bar
local top = Instance.new("Frame", main)
top.Size = UDim2.new(1,0,0,42)
top.BackgroundColor3 = Color3.fromRGB(24,24,24)
Instance.new("UICorner", top).CornerRadius = UDim.new(0,18)

local title = Instance.new("TextLabel", top)
title.Text = "🔥 FRIGHT HUB"
title.Size = UDim2.fromScale(1,1)
title.BackgroundTransparency = 1
title.TextColor3 = accent
title.Font = Fonts[Config.Font]
title.TextSize = 18

-- Minimize
local minimized = false
local minBtn = Instance.new("TextButton", top)
minBtn.Text = "–"
minBtn.Size = UDim2.new(0,40,0,40)
minBtn.Position = UDim2.new(1,-45,0,1)
minBtn.BackgroundTransparency = 1
minBtn.TextColor3 = Color3.new(1,1,1)
minBtn.Font = Enum.Font.GothamBold

minBtn.MouseButton1Click:Connect(function()
    minimized = not minimized
    main.Size = minimized and UDim2.fromScale(0.45,0.08) or UDim2.fromScale(0.45,0.55)
end)

-- Sidebar
local sidebar = Instance.new("Frame", main)
sidebar.Size = UDim2.new(0,140,1,-42)
sidebar.Position = UDim2.new(0,0,0,42)
sidebar.BackgroundColor3 = Color3.fromRGB(22,22,22)

-- Content
local content = Instance.new("Frame", main)
content.Size = UDim2.new(1,-140,1,-42)
content.Position = UDim2.new(0,140,0,42)
content.BackgroundTransparency = 1

-- Pages
local tabs = {"Utilities","Movement","Spawner","Customize","Config"}
local pages = {}

for _,t in ipairs(tabs) do
    local p = Instance.new("ScrollingFrame", content)
    p.Size = UDim2.fromScale(1,1)
    p.CanvasSize = UDim2.fromScale(0,2)
    p.ScrollBarImageTransparency = 1
    p.Visible = false
    pages[t] = p
end
pages.Utilities.Visible = true

-- Sidebar buttons
for i,t in ipairs(tabs) do
    local b = Instance.new("TextButton", sidebar)
    b.Size = UDim2.new(1,-10,0,36)
    b.Position = UDim2.new(0,5,0,10+(i-1)*40)
    b.Text = t
    b.Font = Fonts[Config.Font]
    b.TextSize = 14
    b.TextColor3 = Color3.fromRGB(220,220,220)
    b.BackgroundColor3 = Color3.fromRGB(30,30,30)
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,8)

    b.MouseButton1Click:Connect(function()
        for _,pg in pairs(pages) do pg.Visible = false end
        pages[t].Visible = true
    end)
end

--================ UI HELPERS =================--
local function Toggle(parent,text,y,callback)
    local btn = Instance.new("TextButton", parent)
    btn.Size = UDim2.new(1,-20,0,40)
    btn.Position = UDim2.new(0,10,0,y)
    btn.BackgroundColor3 = Color3.fromRGB(32,32,32)
    btn.TextColor3 = Color3.new(1,1,1)
    btn.Text = text.." : OFF"
    btn.Font = Fonts[Config.Font]
    btn.TextSize = 14
    Instance.new("UICorner", btn).CornerRadius = UDim.new(0,10)

    local on = false
    btn.MouseButton1Click:Connect(function()
        on = not on
        btn.Text = text.." : "..(on and "ON" or "OFF")
        btn.TextColor3 = on and accent or Color3.new(1,1,1)
        if callback then callback(on) end
    end)
end

local function Slider(parent,text,y,min,max,value,callback)
    local label = Instance.new("TextLabel", parent)
    label.Text = text..": "..value
    label.Size = UDim2.new(1,-20,0,20)
    label.Position = UDim2.new(0,10,0,y)
    label.BackgroundTransparency = 1
    label.TextColor3 = Color3.new(1,1,1)
    label.Font = Fonts[Config.Font]

    local bar = Instance.new("Frame", parent)
    bar.Size = UDim2.new(1,-20,0,6)
    bar.Position = UDim2.new(0,10,0,y+25)
    bar.BackgroundColor3 = Color3.fromRGB(40,40,40)
    Instance.new("UICorner", bar).CornerRadius = UDim.new(1,0)

    local fill = Instance.new("Frame", bar)
    fill.Size = UDim2.new((value-min)/(max-min),0,1,0)
    fill.BackgroundColor3 = accent
    Instance.new("UICorner", fill).CornerRadius = UDim.new(1,0)

    bar.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseButton1 then
            local x = math.clamp((i.Position.X-bar.AbsolutePosition.X)/bar.AbsoluteSize.X,0,1)
            local val = math.floor(min+(max-min)*x)
            fill.Size = UDim2.new(x,0,1,0)
            label.Text = text..": "..val
            if callback then callback(val) end
        end
    end)
end

--================ UTILITIES =================--
Toggle(pages.Utilities,"FPS Booster",10,function(v)
    Config.FPSBoost = v
    Lighting.GlobalShadows = not v
    SaveConfig()
end)

--================ MOVEMENT =================--
Slider(pages.Movement,"Walk Speed",10,10,100,Config.WalkSpeed,function(v)
    Config.WalkSpeed = v
    local hum = Player.Character and Player.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum.WalkSpeed = v end
    SaveConfig()
end)

Slider(pages.Movement,"Jump Power",70,20,150,Config.JumpPower,function(v)
    Config.JumpPower = v
    local hum = Player.Character and Player.Character:FindFirstChildOfClass("Humanoid")
    if hum then hum.JumpPower = v end
    SaveConfig()
end)

--================ BRAINROT SPAWNER (REAL SANDBOX) =================--
local Spawned = {}

local Brainrots = {
    ["Red Brainrot"] = Color3.fromRGB(255,80,80),
    ["Green Brainrot"] = Color3.fromRGB(80,255,80),
    ["Purple Brainrot"] = Color3.fromRGB(180,80,255)
}

local selected = "Red Brainrot"

local y = 10
for name,_ in pairs(Brainrots) do
    local b = Instance.new("TextButton", pages.Spawner)
    b.Size = UDim2.new(1,-20,0,34)
    b.Position = UDim2.new(0,10,0,y)
    b.Text = name
    b.Font = Fonts[Config.Font]
    b.TextSize = 14
    b.TextColor3 = Color3.new(1,1,1)
    b.BackgroundColor3 = Color3.fromRGB(32,32,32)
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,8)

    b.MouseButton1Click:Connect(function()
        selected = name
    end)

    y += 40
end

Slider(pages.Spawner,"Amount",y,1,10,3,function(v)
    _G.SpawnAmount = v
end)

Toggle(pages.Spawner,"Spawn Brainrot",y+80,function(on)
    if not on then return end
    for i=1,(_G.SpawnAmount or 3) do
        local p = Instance.new("Part", workspace)
        p.Size = Vector3.new(2,2,2)
        p.Color = Brainrots[selected]
        p.Material = Enum.Material.Neon
        p.Position = Player.Character.HumanoidRootPart.Position + Vector3.new(math.random(-5,5),3,math.random(-5,5))
        table.insert(Spawned,p)
    end
end)

Toggle(pages.Spawner,"Clear Spawned",y+130,function()
    for _,p in ipairs(Spawned) do
        if p then p:Destroy() end
    end
    table.clear(Spawned)
end)

--================ CUSTOMIZE =================--
Slider(pages.Customize,"Theme Red",10,0,255,Config.Theme[1],function(v)
    Config.Theme[1] = v
    accent = Color3.fromRGB(unpack(Config.Theme))
    title.TextColor3 = accent
    SaveConfig()
end)

-- Font Picker
local fy = 70
for name,_ in pairs(Fonts) do
    local b = Instance.new("TextButton", pages.Customize)
    b.Size = UDim2.new(1,-20,0,32)
    b.Position = UDim2.new(0,10,0,fy)
    b.Text = "Font: "..name
    b.Font = Fonts[Config.Font]
    b.TextSize = 14
    b.TextColor3 = Color3.new(1,1,1)
    b.BackgroundColor3 = Color3.fromRGB(32,32,32)
    Instance.new("UICorner", b).CornerRadius = UDim.new(0,8)

    b.MouseButton1Click:Connect(function()
        Config.Font = name
        SaveConfig()
    end)

    fy += 38
end

-- Discord Button
local discord = Instance.new("TextButton", pages.Customize)
discord.Size = UDim2.new(1,-20,0,40)
discord.Position = UDim2.new(0,10,0,fy+10)
discord.Text = "Join Discord Server"
discord.Font = Enum.Font.GothamBold
discord.TextSize = 14
discord.TextColor3 = Color3.new(1,1,1)
discord.BackgroundColor3 = Color3.fromRGB(88,101,242)
Instance.new("UICorner", discord).CornerRadius = UDim.new(0,10)

local DISCORD_LINK = "https://discord.gg/YOURSERVER"

discord.MouseButton1Click:Connect(function()
    if setclipboard then
        setclipboard(DISCORD_LINK)
    end
end)

print("🔥 FRIGHT HUB LOADED — FINAL LEGIT VERSION")
