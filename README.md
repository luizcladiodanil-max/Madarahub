-- Kaitum Blox Fruits v4 + Level + CD + Soul Guitar + Lua Cheia
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Player = Players.LocalPlayer
local Character = Player.Character or Player.CharacterAdded:Wait()
local Humanoid = Character:WaitForChild("Humanoid")
local Backpack = Player:WaitForChild("Backpack")

-- Configurações (ajuste conforme descoberto no jogo)
local WANTED_LEVEL = 2400
local WANTED_DEVICE = "Soul Guitar"
local LUNA_CHEIA_SERVER_ID = "1234567890" -- Substitua pelo ID do server com Lua cheia

-- Função pra farmar monstros (use os nomes descobertos no Passo 3)
local function FarmMonsters(monsterName)
    for _, enemy in pairs(workspace.Monsters:GetChildren()) do
        if enemy.Name:lower():find(monsterName) and enemy:FindFirstChild("Humanoid") and enemy.Humanoid.Health > 0 then
            Humanoid:MoveTo(enemy.HumanoidRootPart.Position)
            task.wait(0.5)
            return true
        end
    end
    return false
end

-- Função pra farmar level
local function FarmLevel()
    while Player.Character and Player.Character:FindFirstChild("Humanoid") and Player.Character.Humanoid.Health > 0 do
        if not FarmMonsters("magnus") and not FarmMonsters("v4") then
            task.wait(1)
        end
    end
end

-- Função pra pegar CD de v4 (use o nome descoberto no Passo 3)
local function GetCD()
    local cds = Backpack:GetChildren()
    for _, cd in pairs(cds) do
        if cd.Name:lower():find("cd_v4") then
            cd.Parent = Character
            return true
        end
    end
    return false
end

-- Função pra verificar Lua Cheia (use o nome descoberto no Passo 4)
local function CheckLuaCheia()
    for _, obj in pairs(workspace:GetChildren()) do
        if obj.Name:lower():find("fullmoon") then
            return true
        end
    end
    return false
end

-- Função pra trocar de servidor (use o RemoteEvent descoberto)
local function ChangeServer(serverId)
    if ReplicatedStorage:FindFirstChild("TeleportServer") then
        ReplicatedStorage.TeleportServer:FireServer(serverId)
    elseif ReplicatedStorage:FindFirstChild("ChangeServer") then
        ReplicatedStorage.ChangeServer:FireServer(serverId)
    else
        warn("RemoteEvent de teleporte não encontrado")
    end
end

-- Loop principal
while Player and Player:IsDescendantOf(game) do
    -- Levelar até 2400
    if Player.Level.Value < WANTED_LEVEL then
        FarmLevel()
        if GetCD() then repeat task.wait() until not Backpack:FindFirstChild("CD_v4") or Player.Level.Value >= WANTED_LEVEL end

    -- Pegar Soul Guitar quando Level >= 2300
    elseif Player.Level.Value >= 2300 and not Backpack:FindFirstChild(WANTED_DEVICE) then
        -- Procura por NPC que vende Soul Guitar (use o nome descoberto no Passo 4)
        for _, npc in pairs(workspace:GetChildren()) do
            if npc.Name:lower():find("soul guitar") then
                Humanoid:MoveTo(npc.HumanoidRootPart.Position)
                task.wait(2)
                if npc:FindFirstChild("ClickDetector") then
                    fireclickdetector(npc.ClickDetector)
                end
            end
        end

    -- Ir pra Lua Cheia quando tiver Level >= 2400 e não tiver trial ativo
    elseif Player.Level.Value >= 2400 and CheckLuaCheia() and not Player.PlayerGui:FindFirstChild("TrialGui") then
        ChangeServer(LUNA_CHEIA_SERVER_ID)

    -- Verifica periodicamente se Lua cheia tá cheia
    else
        if not CheckLuaCheia() then
            ChangeServer("OUTRO_SERVER_ID") -- Troca pra outro server pra encontrar Lua cheia
        end
    end
    task.wait(3)
end
