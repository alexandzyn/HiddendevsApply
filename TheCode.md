-- hello hiddens devs guy theres more to this since its a full game i made bymyself so i can only send one script since i will be busy hope i get accepted tho

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")
local GroupService = game:GetService("GroupService")
local SoundService = game:GetService("SoundService")

local Leaderstats = require(ReplicatedStorage.Framework.Systems.Data.Leaderstats)
local RollConfig = require(ReplicatedStorage.Framework.Systems.Rolling.RollConfig)
local BiomeData = require(ReplicatedStorage.Framework.Systems.Biomes.BiomeData)
local BiomeValue = ReplicatedStorage.Configuration.Biome

local RollRemote = ReplicatedStorage.Remotes.Events:WaitForChild("Roll")
local AutorollRemote = ReplicatedStorage.Remotes.Events:WaitForChild("Autoroll")
local RollRewardRemote = ReplicatedStorage.Remotes.Events:WaitForChild("RollReward")

local cashVFX = workspace.Cash
local sfxFolder = SoundService.SFX

local RollServer = {
	PlayerCooldowns = {},
	AutorollPlayers = {},
	AutorollLoops = {}
}

_G.RollServer = RollServer

local function IsInGroup(player)
	if not RollConfig.Autoroll.RequiresGroup then
		return true
	end
	if RollConfig.Autoroll.GroupId == 0 then
		return true
	end
	local success, isInGroup = pcall(function()
		return player:IsInGroup(RollConfig.Autoroll.GroupId)
	end)
	return success and isInGroup
end

local function CanRoll(player)
	local lastRoll = RollServer.PlayerCooldowns[player.UserId]
	if not lastRoll then return true end

	local profile = Leaderstats.GetProfile(player)
	if not profile then return false end

	local cooldownReduction = Leaderstats.GetRollCooldownReduction(player)
	local cooldown = RollConfig.GetRollCooldown(cooldownReduction)

	return (tick() - lastRoll) >= cooldown
end

local function EmitFromModel(model)
	if not model then return end
	for _, v in ipairs(model:GetDescendants()) do
		if v:IsA("ParticleEmitter") then
			v:Emit(v:GetAttribute("EmitCount") or 10)
		end
	end
end

local function GetBiomeMultiplier()
	local currentBiome = BiomeValue.Value
	if currentBiome == "" then return 1 end

	local biomeData = BiomeData.Biomes[currentBiome]
	if not biomeData then return 1 end

	return biomeData.CashMultiplier
end

local function GiveReward(player)
	local profile = Leaderstats.GetProfile(player)
	if not profile then return end

	local moneyMultiplier = Leaderstats.GetMoneyMultiplier(player)
	local biomeMultiplier = GetBiomeMultiplier()
	local totalMultiplier = moneyMultiplier * biomeMultiplier

	local money = RollConfig.GetRandomMoney(totalMultiplier)
	local snowflakes = RollConfig.GetRandomSnowflakes()

	Leaderstats.AddMoney(player, money)
	Leaderstats.AddRolls(player, 1)

	if snowflakes > 0 then
		local data = Leaderstats.GetData(player)
		if data then
			data.Snowflakes = (tonumber(data.Snowflakes) or 0) + snowflakes
			local leaderstats = player:FindFirstChild("leaderstats")
			if leaderstats then
				local hiddenStats = leaderstats:FindFirstChild("HiddenStats")
				if hiddenStats then
					local snowflakeStat = hiddenStats:FindFirstChild("Snowflakes")
					if snowflakeStat then
						snowflakeStat.Value = data.Snowflakes
					end
				end
			end
		end
	end

	if money >= 1000000 then
		EmitFromModel(cashVFX:FindFirstChild("1MEmit"))
		local sound = sfxFolder:FindFirstChild("1mroll")
		if sound then sound:Play() end
	elseif money >= 100000 then
		EmitFromModel(cashVFX:FindFirstChild("100KEmit"))
		local sound = sfxFolder:FindFirstChild("100kroll")
		if sound then sound:Play() end
	end

	RollRewardRemote:FireClient(player, money, snowflakes)
end

local function PerformRoll(player)
	if not CanRoll(player) then return false end
	RollServer.PlayerCooldowns[player.UserId] = tick()
	GiveReward(player)
	return true
end

local function StartAutoroll(player)
	if RollServer.AutorollLoops[player.UserId] then return end
	RollServer.AutorollPlayers[player.UserId] = true
	RollServer.AutorollLoops[player.UserId] = task.spawn(function()
		while RollServer.AutorollPlayers[player.UserId] and player.Parent do
			if CanRoll(player) then
				PerformRoll(player)
			end
			task.wait(0.5)
		end
		RollServer.AutorollLoops[player.UserId] = nil
	end)
end

local function StopAutoroll(player, reason)
	RollServer.AutorollPlayers[player.UserId] = nil
	if RollServer.AutorollLoops[player.UserId] then
		task.cancel(RollServer.AutorollLoops[player.UserId])
		RollServer.AutorollLoops[player.UserId] = nil
	end
	AutorollRemote:FireClient(player, false, reason)
end

RollRemote.OnServerEvent:Connect(function(player)
	if not player or not player.Parent then return end
	PerformRoll(player)
end)

AutorollRemote.OnServerEvent:Connect(function(player, enabled)
	if not player or not player.Parent then return end
	if enabled then
		if not IsInGroup(player) then
			StopAutoroll(player, "You must join the group to use Autoroll")
			return
		end
		StartAutoroll(player)
	else
		StopAutoroll(player)
	end
end)

Players.PlayerRemoving:Connect(function(player)
	StopAutoroll(player)
	RollServer.PlayerCooldowns[player.UserId] = nil
end)
