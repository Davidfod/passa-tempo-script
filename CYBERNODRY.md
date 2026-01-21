--[[ 
    CLASH ROYALE DEFINITIVO: PLACAR E TIMER NO TOPO
    - Timer centralizado de 3 minutos
    - Placar de troféus (bases destruídas) nas laterais
    - Finalização automática por tempo ou destruição do Rei
    - Sem apagar nada do script original
]]

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local UserInputService = game:GetService("UserInputService")

-- VARIÁVEIS DE ESTADO
local playerElixir = 0
local botElixir = 0
local maxElixir = 10
local gameRunning = true
local selectedPlayerCard = nil
local timeLeft = 180 
local playerPoints = 0
local botPoints = 0

local deck = {
	{name = "Corredor", cost = 4, hp = 800, dmg = 45, color = Color3.fromRGB(255, 120, 0)},
	{name = "P.E.K.K.A", cost = 7, hp = 2200, dmg = 190, color = Color3.fromRGB(120, 0, 255)},
	{name = "Mago", cost = 5, hp = 600, dmg = 55, color = Color3.fromRGB(0, 160, 255)},
	{name = "Gigante", cost = 5, hp = 1800, dmg = 35, color = Color3.fromRGB(255, 180, 80)}
}

-- 1. INTERFACE PRINCIPAL
local MainGui = Instance.new("ScreenGui", playerGui)
MainGui.Name = "ClashGuiCompetitive"

local BG = Instance.new("Frame", MainGui)
BG.Size = UDim2.new(1, 0, 1, 0)
BG.BackgroundColor3 = Color3.new(0, 0, 0)
BG.BackgroundTransparency = 0.2

local Arena = Instance.new("Frame", BG)
Arena.Size = UDim2.new(0, 400, 0, 600)
Arena.Position = UDim2.new(0.5, -200, 0.45, -300)
Arena.BackgroundColor3 = Color3.fromRGB(34, 139, 34)
Arena.ClipsDescendants = true

-- NOVO DISPLAY DE TOPO (PLACAR E TIMER)
local ScoreBar = Instance.new("Frame", Arena)
ScoreBar.Size = UDim2.new(1, 0, 0, 40)
ScoreBar.Position = UDim2.new(0, 0, 0, 0)
ScoreBar.BackgroundColor3 = Color3.new(0, 0, 0)
ScoreBar.BackgroundTransparency = 0.3
ScoreBar.ZIndex = 5

local TimerLabel = Instance.new("TextLabel", ScoreBar)
TimerLabel.Size = UDim2.new(0.3, 0, 1, 0)
TimerLabel.Position = UDim2.new(0.35, 0, 0, 0)
TimerLabel.Text = "3:00"
TimerLabel.TextColor3 = Color3.new(1, 1, 1)
TimerLabel.TextScaled = true
TimerLabel.BackgroundTransparency = 1
TimerLabel.Font = Enum.Font.GothamBold
TimerLabel.ZIndex = 6

local PlayerScoreLabel = Instance.new("TextLabel", ScoreBar)
PlayerScoreLabel.Size = UDim2.new(0.3, 0, 0.8, 0)
PlayerScoreLabel.Position = UDim2.new(0.05, 0, 0.1, 0)
PlayerScoreLabel.Text = "🏆 VOCÊ: 0"
PlayerScoreLabel.TextColor3 = Color3.new(0, 0.8, 1)
PlayerScoreLabel.TextScaled = true
PlayerScoreLabel.BackgroundTransparency = 1
PlayerScoreLabel.Font = Enum.Font.GothamBold
PlayerScoreLabel.ZIndex = 6

local BotScoreLabel = Instance.new("TextLabel", ScoreBar)
BotScoreLabel.Size = UDim2.new(0.3, 0, 0.8, 0)
BotScoreLabel.Position = UDim2.new(0.65, 0, 0.1, 0)
BotScoreLabel.Text = "BOT: 0 🏆"
BotScoreLabel.TextColor3 = Color3.new(1, 0.2, 0.2)
BotScoreLabel.TextScaled = true
BotScoreLabel.BackgroundTransparency = 1
BotScoreLabel.Font = Enum.Font.GothamBold
BotScoreLabel.ZIndex = 6

-- BARRA DE ELIXIR VERTICAL
local ElixirContainer = Instance.new("Frame", BG)
ElixirContainer.Size = UDim2.new(0, 30, 0, 300)
ElixirContainer.Position = UDim2.new(0.5, 210, 0.45, -150)
ElixirContainer.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
local ElixirBarFill = Instance.new("Frame", ElixirContainer)
ElixirBarFill.Size = UDim2.new(1, 0, 0, 0)
ElixirBarFill.Position = UDim2.new(0, 0, 1, 0)
ElixirBarFill.AnchorPoint = Vector2.new(0, 1)
ElixirBarFill.BackgroundColor3 = Color3.fromRGB(200, 0, 255)
local ElixirValueLabel = Instance.new("TextLabel", ElixirContainer)
ElixirValueLabel.Size = UDim2.new(1, 0, 0, 30)
ElixirValueLabel.Position = UDim2.new(0, 0, 0, -35)
ElixirValueLabel.TextColor3 = Color3.new(1,1,1)
ElixirValueLabel.BackgroundTransparency = 1

-- SISTEMA DE VIDA E TORRES
local towers = {}
local activeUnits = {}

local function createHealthBar(parent)
	local hb = Instance.new("Frame", parent)
	hb.Size = UDim2.new(1.2, 0, 0.2, 0)
	hb.Position = UDim2.new(-0.1, 0, -0.3, 0)
	hb.BackgroundColor3 = Color3.new(0, 0, 0)
	local fill = Instance.new("Frame", hb)
	fill.Size = UDim2.new(1, 0, 1, 0)
	fill.BackgroundColor3 = Color3.new(0, 1, 0)
	fill.BorderSizePixel = 0
	return fill
end

local function createTower(pos, color, name, isBot, isKing)
	local t = Instance.new("Frame", Arena)
	t.Size = UDim2.new(0.18, 0, 0.08, 0)
	t.Position = pos
	t.BackgroundColor3 = color
	local label = Instance.new("TextLabel", t)
	label.Size = UDim2.new(1,0,1,0) label.Text = name label.BackgroundTransparency = 1 label.TextColor3 = Color3.new(1,1,1)
	local hpMax = isKing and 3500 or 2000
	local hBar = createHealthBar(t)
	local data = {gui = t, hp = hpMax, hpMax = hpMax, bar = hBar, isBot = isBot, isKing = isKing, side = (pos.X.Scale < 0.5 and "L" or "R")}
	table.insert(towers, data)
	return data
end

createTower(UDim2.new(0.41, 0, 0.88, 0), Color3.new(0,0,1), "REI", false, true)
createTower(UDim2.new(0.15, 0, 0.75, 0), Color3.new(0,0,0.7), "P1", false, false)
createTower(UDim2.new(0.67, 0, 0.75, 0), Color3.new(0,0,0.7), "P2", false, false)
createTower(UDim2.new(0.41, 0, 0.04, 0), Color3.new(1,0,0), "BOT", true, true)
createTower(UDim2.new(0.15, 0, 0.17, 0), Color3.new(0.7,0,0), "B1", true, false)
createTower(UDim2.new(0.67, 0, 0.17, 0), Color3.new(0.7,0,0), "B2", true, false)

-- LOGICA DE FIM DE PARTIDA
local function endGame()
    gameRunning = false
    local msg = (playerPoints > botPoints) and "VITÓRIA!" or (botPoints > playerPoints) and "DERROTA!" or "EMPATE!"
    local finalUI = Instance.new("TextLabel", BG)
    finalUI.Size = UDim2.new(0.8, 0, 0.2, 0)
    finalUI.Position = UDim2.new(0.1, 0, 0.4, 0)
    finalUI.Text = msg.."\n"..playerPoints.." VS "..botPoints
    finalUI.BackgroundColor3 = Color3.new(0,0,0)
    finalUI.TextColor3 = Color3.new(1,1,1)
    finalUI.TextScaled = true
    finalUI.ZIndex = 10
end

-- SPAWN E COMBATE
local ponteXPositions = {0.2, 0.75}

function spawnUnit(data, isBot, spawnPos)
	if not gameRunning then return end
	local unit = Instance.new("Frame", Arena)
	unit.Size = UDim2.new(0, 26, 0, 26)
	unit.BackgroundColor3 = data.color
	unit.Position = spawnPos
	Instance.new("UICorner", unit)
	local stats = {gui = unit, hp = data.hp, hpMax = data.hp, dmg = data.dmg, bar = createHealthBar(unit), isBot = isBot, side = (spawnPos.X.Scale < 0.5 and "L" or "R")}
	table.insert(activeUnits, stats)

	task.spawn(function()
		local myBridgeX = (stats.side == "L") and ponteXPositions[1] or ponteXPositions[2]
		while stats.hp > 0 and gameRunning do
			local target = nil
			for _, o in ipairs(activeUnits) do
				if o.isBot ~= isBot and o.hp > 0 then
					if (unit.Position.Y.Scale - o.gui.Position.Y.Scale)^2 + (unit.Position.X.Scale - o.gui.Position.X.Scale)^2 < 0.005 then target = o break end
				end
			end
			if not target then
				for _, t in ipairs(towers) do
					if t.isBot ~= isBot and t.hp > 0 then
						if (unit.Position.Y.Scale - t.gui.Position.Y.Scale)^2 + (unit.Position.X.Scale - t.gui.Position.X.Scale)^2 < 0.006 then target = t break end
					end
				end
			end

			if target then
				target.hp = target.hp - stats.dmg
				target.bar.Size = UDim2.new(math.max(0, target.hp/target.hpMax), 0, 1, 0)
				if target.hp <= 0 and target.gui.Visible then
					target.gui.Visible = false
					if isBot then playerPoints = playerPoints + 1 else botPoints = botPoints + 1 end
					PlayerScoreLabel.Text = "🏆 VOCÊ: "..playerPoints
					BotScoreLabel.Text = botPoints.." :BOT 🏆"
					if target.isKing then endGame() end
				end
				task.wait(0.7)
			else
				local curX, curY = unit.Position.X.Scale, unit.Position.Y.Scale
				local dirY = isBot and 0.006 or -0.006
				local lateralViva = false
				for _, t in ipairs(towers) do if t.isBot ~= isBot and not t.isKing and t.side == stats.side and t.hp > 0 then lateralViva = true break end end
				
				local focoX = myBridgeX
				if (isBot and curY > 0.45) or (not isBot and curY < 0.50) then
					focoX = lateralViva and (stats.side == "L" and 0.15 or 0.67) or 0.41
				end
				unit.Position = UDim2.new(curX + (focoX - curX) * 0.05, 0, math.clamp(curY + dirY, 0.02, 0.95), 0)
				task.wait(0.1)
			end
		end
		unit:Destroy()
	end)
end

-- TIMER E ELIXIR
task.spawn(function()
	while gameRunning and timeLeft > 0 do
		timeLeft = timeLeft - 1
		TimerLabel.Text = string.format("%d:%02d", math.floor(timeLeft / 60), timeLeft % 60)
		if playerElixir < maxElixir then playerElixir = playerElixir + 1 end
		if botElixir < maxElixir then botElixir = botElixir + 1 end
		ElixirBarFill.Size = UDim2.new(1, 0, playerElixir/maxElixir, 0)
		ElixirValueLabel.Text = tostring(playerElixir)
		if botElixir >= 7 then
			task.wait(math.random(2, 4))
			spawnUnit(deck[math.random(1, #deck)], true, UDim2.new(ponteXPositions[math.random(1,2)], -13, 0.1, 0))
			botElixir = botElixir - 5
		end
		if timeLeft <= 0 then endGame() end
		task.wait(1)
	end
end)

-- INTERFACE (PONTES, RIO, DECK)
function bridge(x)
	local b = Instance.new("Frame", Arena); b.Size = UDim2.new(0.18, 0, 0.08, 0); b.Position = UDim2.new(x - 0.09, 0, 0.46, 0); b.BackgroundColor3 = Color3.fromRGB(120, 70, 30); b.ZIndex = 2
end
bridge(0.25) bridge(0.75)
local River = Instance.new("Frame", Arena); River.Size = UDim2.new(1, 0, 0.05, 0); River.Position = UDim2.new(0, 0, 0.475, 0); River.BackgroundColor3 = Color3.fromRGB(30, 80, 200)
local DeckFrame = Instance.new("Frame", BG); DeckFrame.Size = UDim2.new(0, 400, 0, 80); DeckFrame.Position = UDim2.new(0.5, -200, 0.88, 0); DeckFrame.BackgroundTransparency = 1
local layout = Instance.new("UIListLayout", DeckFrame); layout.FillDirection = Enum.FillDirection.Horizontal; layout.Padding = UDim.new(0, 5)

for _, card in ipairs(deck) do
	local btn = Instance.new("TextButton", DeckFrame); btn.Size = UDim2.new(0, 95, 0, 75); btn.Text = card.name.."\n"..card.cost
	btn.MouseButton1Click:Connect(function() if playerElixir >= card.cost then selectedPlayerCard = card end end)
	task.spawn(function() while task.wait(0.2) do btn.BackgroundColor3 = (playerElixir >= card.cost) and card.color or Color3.new(0.1,0.1,0.1) end end)
end

Arena.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 and selectedPlayerCard and gameRunning then
		local mousePos = UserInputService:GetMouseLocation()
		local relX = (mousePos.X - Arena.AbsolutePosition.X) / Arena.AbsoluteSize.X
		local relY = (mousePos.Y - Arena.AbsolutePosition.Y) / Arena.AbsoluteSize.Y
		if relY > 0.55 and playerElixir >= selectedPlayerCard.cost then
			playerElixir = playerElixir - selectedPlayerCard.cost
			spawnUnit(selectedPlayerCard, false, UDim2.new(relX, -13, relY, -13))
			selectedPlayerCard = nil
		end
	end
end)

local function createTopBtn(txt, xPos, color, cb)
    local btn = Instance.new("TextButton", MainGui); btn.Size = UDim2.new(0, 40, 0, 40); btn.Position = UDim2.new(xPos, -40, 0.05, 0); btn.Text = txt; btn.BackgroundColor3 = color; btn.TextColor3 = Color3.new(1, 1, 1); btn.MouseButton1Click:Connect(cb)
end
createTopBtn("X", 0.95, Color3.new(0.7, 0, 0), function() MainGui:Destroy() end)
createTopBtn("-", 0.90, Color3.new(0.2, 0.2, 0.2), function() BG.Visible = not BG.Visible end)
