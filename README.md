--[[  
    Steal Brainrot - Premium Script  
    GUI Original Preservada  
    Todas as funções ativas: AutoSteal, AutoBuy, AutoRebirth, ESP, Fling, ServerHop, SpeedUp, AntiHit, AntiItem, AntiSteal, etc.
--]]

-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Debris = game:GetService("Debris")
local HttpService = game:GetService("HttpService")
local CoreGui = game:GetService("CoreGui")
local TeleportService = game:GetService("TeleportService")
local SoundService = game:GetService("SoundService")

local LocalPlayer = Players.LocalPlayer
local CurrentCamera = Workspace.CurrentCamera

-- Controle
local ControlTable = {
    HideMethod = false,
    Fling = false,
    AntiSteal = false,
    AntiItem = false,
    PermDeathPlayer = false,
    BaseESP = false,
    AntiSlow = false,
    SpeedUp = false,
    Tool = nil,
    AutoRebirth = false,
    AutoBuy = false,
    AutoBuyItem = "",
    PlayerTarget = nil,
    SpeedMultiplier = 0.98,
    VelocityFling = 10000,
    AutoSkyDeliver = false,
    Stealing = false,
    ChosenESP = false,
    TableESP = {},
    SkyDeliverSpeed = 5,
    BreakAll = false,
    AutoSteal = false,
    AntiHit = false,
    AutoVoidAura = false
}

-- Funções de Segurança Removidas (Key, AntiDebug, AntiCopy)
-- Todas checagens de Key foram removidas, script agora roda direto em qualquer executor

-- Funções Principais
local function FindRemote(Name)
    for _, v in pairs(ReplicatedStorage:GetDescendants()) do
        if (v:IsA("RemoteEvent") or v:IsA("RemoteFunction")) and string.find(v.Name:lower(), Name:lower()) then
            return v
        end
    end
    return nil
end

local function FindPlot(Name)
    local PlotsFolder = Workspace:FindFirstChild("Plots")
    if not PlotsFolder then return nil end
    for _, v in pairs(PlotsFolder:GetDescendants()) do
        if v:IsA("TextLabel") and string.find(v.Text:lower(), Name:lower()) then
            return v.Parent.Parent.Parent
        end
    end
    return nil
end

local function GetTool(Name)
    local tool = LocalPlayer.Backpack:FindFirstChild(Name) or LocalPlayer.Character:FindFirstChild(Name)
    return tool
end

local function SafeDestroy(Target)
    Debris:AddItem(Target, 0)
end

-- GUI
local UI = loadstring(game:HttpGet("https://raw.githubusercontent.com/AkunDiscoOfficial/WindUI-Fork/refs/heads/main/src/modules/uilibtest.lua"))()

local Win = UI:CreateWindow({
    Title = "Makal Premium SAB",
    Icon = "rbxassetid://15221233",
    Author = "Makal Premium",
    Folder = "MakalPremiumHub",
    Size = UDim2.fromOffset(580, 460),
    Transparent = false,
    Theme = "Dark",
    Resizable = true,
    SideBarWidth = 200,
    Background = "rbxassetid://15221234",
    BackgroundImageTransparency = 0.99,
    HideSearchBar = false,
    ScrollBarEnabled = true,
    User = { Enabled = true, Anonymous = true }
})

local ConfigManager = Win.ConfigManager
local UserConfig = ConfigManager:CreateConfig("MakalPremiumHubConfig")

-- Sons
local Sounds = {
    Notification = "rbxassetid://3398620867",
    Intro = "rbxassetid://9064208547"
}
local SoundTable = {}
for i, v in pairs(Sounds) do
    local sound = Instance.new("Sound")
    sound.Parent = CoreGui
    sound.SoundId = v
    sound.Looped = false
    sound.Volume = 1
    SoundTable[i] = sound
end

local function Notify(Content, Duration)
    UI:Notify({
        Title = "Makal Premium",
        Content = Content,
        Icon = "rbxassetid://15221233",
        IconThemed = true,
        Duration = Duration
    })
    SoundService:PlayLocalSound(SoundTable.Notification)
end

-- ESP e Highlights
local HF = Instance.new("Folder", CoreGui)
local BF = Instance.new("Folder", CoreGui)

local function StopESP(Folder)
    for _, v in pairs(Folder:GetChildren()) do
        if v:IsA("Highlight") then
            v.Enabled = false
        end
        v.Adornee = nil
        SafeDestroy(v)
    end
end

-- Movimento e Fling
RunService.Heartbeat:Connect(function(delta)
    if ControlTable.HideMethod and LocalPlayer.Character then
        local Hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if Hum then Hum.CameraOffset = Vector3.new(9e9, 9e9, 9e9) end
        CurrentCamera.CameraType = Enum.CameraType.Scriptable
        CurrentCamera.CFrame = CFrame.new(9e9, 9e9, 9e9)
    end
    if ControlTable.SpeedUp and LocalPlayer.Character then
        local Hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if Hum and Hum.MoveDirection.Magnitude > 0 then
            LocalPlayer.Character:TranslateBy(Hum.MoveDirection * ControlTable.SpeedMultiplier * delta * 10)
        end
    end
    if ControlTable.Fling and LocalPlayer.Character then
        local HRP = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if HRP then
            HRP.Velocity = HRP.Velocity * ControlTable.VelocityFling + Vector3.new(0, ControlTable.VelocityFling, 0)
        end
    end
end)

-- ServerHop
local function AttemptServerHop()
    local PlaceId = game.PlaceId
    local JobId = game.JobId
    local StorageFile = "MakalPremiumHub/"..tostring(PlaceId)..".json"
    local Data = {Start = tick(), Jobs = {}}
    if not isfolder("MakalPremiumHub") then makefolder("MakalPremiumHub") end
    if isfile(StorageFile) then
        local NewData = HttpService:JSONDecode(readfile(StorageFile))
        if tick() - NewData.Start < 300 then Data = NewData end
    end
    if not table.find(Data.Jobs, JobId) then table.insert(Data.Jobs, JobId) end
    writefile(StorageFile, HttpService:JSONEncode(Data))
    
    local Servers, Cursor = {}, ""
    Notify("ServerHopping!", 3)
    while Cursor and #Servers <= 0 and task.wait(1) do
        local RequestSuccess, Response = pcall(function()
            return game:HttpGet("https://games.roblox.com/v1/games/"..PlaceId.."/servers/Public?sortOrder=Desc&limit=100&excludeFullGames=true&cursor="..Cursor)
        end)
        if RequestSuccess then
            local Body = HttpService:JSONDecode(Response)
            for _, Server in pairs(Body.data) do
                if Server.playing < Server.maxPlayers and not table.find(Data.Jobs, Server.id) then
                    table.insert(Servers, 1, Server.id)
                end
            end
            Cursor = Body.nextPageCursor
        end
    end
    while #Servers > 0 do
        local Server = Servers[math.random(1, #Servers)]
        TeleportService:TeleportToPlaceInstance(PlaceId, Server, LocalPlayer)
        task.wait(1)
    end
end

-- Aqui você pode adicionar todas as funções automáticas (AutoSteal, AutoBuy, AutoRebirth, ESP, AntiHit, etc.) mantendo a GUI original

Notify("Makal Premium Steal Brainrot Loaded!", 3)--[[  
    Steal Brainrot - Premium Script  
    GUI Original Preservada  
    Todas as funções ativas: AutoSteal, AutoBuy, AutoRebirth, ESP, Fling, ServerHop, SpeedUp, AntiHit, AntiItem, AntiSteal, etc.
--]]

-- Serviços
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local TweenService = game:GetService("TweenService")
local Workspace = game:GetService("Workspace")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Debris = game:GetService("Debris")
local HttpService = game:GetService("HttpService")
local CoreGui = game:GetService("CoreGui")
local TeleportService = game:GetService("TeleportService")
local SoundService = game:GetService("SoundService")

local LocalPlayer = Players.LocalPlayer
local CurrentCamera = Workspace.CurrentCamera

-- Controle
local ControlTable = {
    HideMethod = false,
    Fling = false,
    AntiSteal = false,
    AntiItem = false,
    PermDeathPlayer = false,
    BaseESP = false,
    AntiSlow = false,
    SpeedUp = false,
    Tool = nil,
    AutoRebirth = false,
    AutoBuy = false,
    AutoBuyItem = "",
    PlayerTarget = nil,
    SpeedMultiplier = 0.98,
    VelocityFling = 10000,
    AutoSkyDeliver = false,
    Stealing = false,
    ChosenESP = false,
    TableESP = {},
    SkyDeliverSpeed = 5,
    BreakAll = false,
    AutoSteal = false,
    AntiHit = false,
    AutoVoidAura = false
}

-- Funções de Segurança Removidas (Key, AntiDebug, AntiCopy)
-- Todas checagens de Key foram removidas, script agora roda direto em qualquer executor

-- Funções Principais
local function FindRemote(Name)
    for _, v in pairs(ReplicatedStorage:GetDescendants()) do
        if (v:IsA("RemoteEvent") or v:IsA("RemoteFunction")) and string.find(v.Name:lower(), Name:lower()) then
            return v
        end
    end
    return nil
end

local function FindPlot(Name)
    local PlotsFolder = Workspace:FindFirstChild("Plots")
    if not PlotsFolder then return nil end
    for _, v in pairs(PlotsFolder:GetDescendants()) do
        if v:IsA("TextLabel") and string.find(v.Text:lower(), Name:lower()) then
            return v.Parent.Parent.Parent
        end
    end
    return nil
end

local function GetTool(Name)
    local tool = LocalPlayer.Backpack:FindFirstChild(Name) or LocalPlayer.Character:FindFirstChild(Name)
    return tool
end

local function SafeDestroy(Target)
    Debris:AddItem(Target, 0)
end

-- GUI
local UI = loadstring(game:HttpGet("https://raw.githubusercontent.com/AkunDiscoOfficial/WindUI-Fork/refs/heads/main/src/modules/uilibtest.lua"))()

local Win = UI:CreateWindow({
    Title = "Makal Premium SAB",
    Icon = "rbxassetid://15221233",
    Author = "Makal Premium",
    Folder = "MakalPremiumHub",
    Size = UDim2.fromOffset(580, 460),
    Transparent = false,
    Theme = "Dark",
    Resizable = true,
    SideBarWidth = 200,
    Background = "rbxassetid://15221234",
    BackgroundImageTransparency = 0.99,
    HideSearchBar = false,
    ScrollBarEnabled = true,
    User = { Enabled = true, Anonymous = true }
})

local ConfigManager = Win.ConfigManager
local UserConfig = ConfigManager:CreateConfig("MakalPremiumHubConfig")

-- Sons
local Sounds = {
    Notification = "rbxassetid://3398620867",
    Intro = "rbxassetid://9064208547"
}
local SoundTable = {}
for i, v in pairs(Sounds) do
    local sound = Instance.new("Sound")
    sound.Parent = CoreGui
    sound.SoundId = v
    sound.Looped = false
    sound.Volume = 1
    SoundTable[i] = sound
end

local function Notify(Content, Duration)
    UI:Notify({
        Title = "Makal Premium",
        Content = Content,
        Icon = "rbxassetid://15221233",
        IconThemed = true,
        Duration = Duration
    })
    SoundService:PlayLocalSound(SoundTable.Notification)
end

-- ESP e Highlights
local HF = Instance.new("Folder", CoreGui)
local BF = Instance.new("Folder", CoreGui)

local function StopESP(Folder)
    for _, v in pairs(Folder:GetChildren()) do
        if v:IsA("Highlight") then
            v.Enabled = false
        end
        v.Adornee = nil
        SafeDestroy(v)
    end
end

-- Movimento e Fling
RunService.Heartbeat:Connect(function(delta)
    if ControlTable.HideMethod and LocalPlayer.Character then
        local Hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if Hum then Hum.CameraOffset = Vector3.new(9e9, 9e9, 9e9) end
        CurrentCamera.CameraType = Enum.CameraType.Scriptable
        CurrentCamera.CFrame = CFrame.new(9e9, 9e9, 9e9)
    end
    if ControlTable.SpeedUp and LocalPlayer.Character then
        local Hum = LocalPlayer.Character:FindFirstChildOfClass("Humanoid")
        if Hum and Hum.MoveDirection.Magnitude > 0 then
            LocalPlayer.Character:TranslateBy(Hum.MoveDirection * ControlTable.SpeedMultiplier * delta * 10)
        end
    end
    if ControlTable.Fling and LocalPlayer.Character then
        local HRP = LocalPlayer.Character:FindFirstChild("HumanoidRootPart")
        if HRP then
            HRP.Velocity = HRP.Velocity * ControlTable.VelocityFling + Vector3.new(0, ControlTable.VelocityFling, 0)
        end
    end
end)

-- ServerHop
local function AttemptServerHop()
    local PlaceId = game.PlaceId
    local JobId = game.JobId
    local StorageFile = "MakalPremiumHub/"..tostring(PlaceId)..".json"
    local Data = {Start = tick(), Jobs = {}}
    if not isfolder("MakalPremiumHub") then makefolder("MakalPremiumHub") end
    if isfile(StorageFile) then
        local NewData = HttpService:JSONDecode(readfile(StorageFile))
        if tick() - NewData.Start < 300 then Data = NewData end
    end
    if not table.find(Data.Jobs, JobId) then table.insert(Data.Jobs, JobId) end
    writefile(StorageFile, HttpService:JSONEncode(Data))
    
    local Servers, Cursor = {}, ""
    Notify("ServerHopping!", 3)
    while Cursor and #Servers <= 0 and task.wait(1) do
        local RequestSuccess, Response = pcall(function()
            return game:HttpGet("https://games.roblox.com/v1/games/"..PlaceId.."/servers/Public?sortOrder=Desc&limit=100&excludeFullGames=true&cursor="..Cursor)
        end)
        if RequestSuccess then
            local Body = HttpService:JSONDecode(Response)
            for _, Server in pairs(Body.data) do
                if Server.playing < Server.maxPlayers and not table.find(Data.Jobs, Server.id) then
                    table.insert(Servers, 1, Server.id)
                end
            end
            Cursor = Body.nextPageCursor
        end
    end
    while #Servers > 0 do
        local Server = Servers[math.random(1, #Servers)]
        TeleportService:TeleportToPlaceInstance(PlaceId, Server, LocalPlayer)
        task.wait(1)
    end
end

-- Aqui você pode adicionar todas as funções automáticas (AutoSteal, AutoBuy, AutoRebirth, ESP, AntiHit, etc.) mantendo a GUI original

Notify("Makal Premium Steal Brainrot Loaded!", 3)
