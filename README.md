-- =============================================================================
-- 1. CARREGANDO A BIBLIOTECA RAYFIELD
-- =============================================================================
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

-- =============================================================================
-- 2. CONFIGURAÇÕES E SERVIÇOS DO ROBLOX
-- =============================================================================
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Variáveis de controle do Círculo, Aimbot e ESP
local AimbotAtivado = false
local EspAtivado = false
local TamanhoRaioVisual = 50 
local VelocidadePuxada = 0.40 
local VelocidadeRainbow = 0.5 

-- Tabela para guardar os efeitos de ESP criados
local HighlightsExistentes = {}

-- =============================================================================
-- 3. CRIANDO O CÍRCULO VAZADO NO CENTRO ABSOLUTO
-- =============================================================================
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "CirculoCentroGui"
ScreenGui.ResetOnSpawn = false
ScreenGui.IgnoreGuiInset = true 
ScreenGui.Parent = PlayerGui

local Circulo = Instance.new("Frame")
Circulo.Name = "Circulo"
Circulo.AnchorPoint = Vector2.new(0.5, 0.5)
Circulo.BackgroundTransparency = 1 
Circulo.Visible = false
Circulo.Parent = ScreenGui

local UICorner = Instance.new("UICorner")
UICorner.CornerRadius = UDim.new(1, 0)
UICorner.Parent = Circulo

local Borda = Instance.new("UIStroke")
Borda.Thickness = 2
Borda.Parent = Circulo

local function alterarTamanho(tamanhoExibido)
    TamanhoRaioVisual = tamanhoExibido * 3 
    Circulo.Size = UDim2.new(0, TamanhoRaioVisual * 2, 0, TamanhoRaioVisual * 2)
end

alterarTamanho(50)

-- =============================================================================
-- FUNÇÃO AUXILIAR: VERIFICA PAREDES PARA O AIMBOT (RAYCAST)
-- =============================================================================
local function estaVisivel(personagemAlvo)
    if not personagemAlvo or not personagemAlvo:FindFirstChild("Head") then return false end
    
    local Origem = Camera.CFrame.Position
    local Destino = personagemAlvo.Head.Position
    local Direcao = Destino - Origem
    
    local ParametrosRaycast = RaycastParams.new()
    ParametrosRaycast.FilterType = Enum.RaycastFilterType.Exclude
    ParametrosRaycast.FilterDescendantsInstances = {LocalPlayer.Character, Camera}
    
    local ResultadoRaycast = workspace:Raycast(Origem, Direcao, ParametrosRaycast)
    
    if not ResultadoRaycast or ResultadoRaycast.Instance:IsDescendantOf(personagemAlvo) then
        return true
    end
    
    return false 
end

-- =============================================================================
-- FUNÇÕES DO SISTEMA DE ESP (HIGHLIGHTS VERMELHOS)
-- =============================================================================
local function adicionarESP(jogador)
    if jogador == LocalPlayer then return end
    
    local function aplicarEfeito(character)
        if not character then return end
        
        if character:FindFirstChild("ESPHighlight") then
            character.ESPHighlight:Destroy()
        end
        
        local Highlight = Instance.new("Highlight")
        Highlight.Name = "ESPHighlight"
        Highlight.FillColor = Color3.fromRGB(255, 0, 0) 
        Highlight.FillTransparency = 0.5 
        Highlight.OutlineColor = Color3.fromRGB(255, 0, 0) 
        Highlight.OutlineTransparency = 0 
        Highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop 
        Highlight.Enabled = EspAtivado
        Highlight.Parent = character
        
        HighlightsExistentes[jogador] = Highlight
    end
    
    aplicarEfeito(jogador.Character)
    jogador.CharacterAdded:Connect(aplicarEfeito)
end

local function removerESP(jogador)
    if HighlightsExistentes[jogador] then
        HighlightsExistentes[jogador]:Destroy()
        HighlightsExistentes[jogador] = nil
    end
end

for _, jogador in ipairs(Players:GetPlayers()) do
    adicionarESP(jogador)
end
Players.PlayerAdded:Connect(adicionarESP)
Players.PlayerRemoving:Connect(removerESP)

-- =============================================================================
-- 4. LÓGICA PARA ENCONTRAR O ALVO NO FOV
-- =============================================================================
local function obterJogadorMaisProximoNoCirculo()
    local AlvoMaisProximo = nil
    local MenorDistanciaDaTela = TamanhoRaioVisual 

    for _, jogador in ipairs(Players:GetPlayers()) do
        if jogador ~= LocalPlayer and jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart") and jogador.Character:FindFirstChild("Humanoid") then
            if jogador.Character.Humanoid.Health > 0 then
                
                if estaVisivel(jogador.Character) then
                    local PosicaoTela, NaTela = Camera:WorldToViewportPoint(jogador.Character.HumanoidRootPart.Position)
                    
                    if NaTela then
                        local CentroDaTela = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
                        local DistanciaDoCentro = (Vector2.new(PosicaoTela.X, PosicaoTela.Y) - CentroDaTela).Magnitude
                        
                        if DistanciaDoCentro < MenorDistanciaDaTela then
                            MenorDistanciaDaTela = DistanciaDoCentro
                            AlvoMaisProximo = jogador
                        end
                    end
                end
                
            end
        end
    end
    return AlvoMaisProximo
end

-- =============================================================================
-- 5. LOOP DE RENDERIZAÇÃO PRINCIPAL
-- =============================================================================
RunService.RenderStepped:Connect(function()
    local CentroX = Camera.ViewportSize.X / 2
    local CentroY = Camera.ViewportSize.Y / 2
    Circulo.Position = UDim2.new(0, CentroX, 0, CentroY)

    local TempoCor = tick() * VelocidadeRainbow
    Borda.Color = Color3.fromHSV(TempoCor % 1, 1, 1)

    if AimbotAtivado then
        local Alvo = obterJogadorMaisProximoNoCirculo()
        
        if Alvo and Alvo.Character and Alvo.Character:FindFirstChild("Head") then
            local PosicaoAlvo = CFrame.new(Camera.CFrame.Position, Alvo.Character.Head.Position)
            Camera.CFrame = Camera.CFrame:Lerp(PosicaoAlvo, VelocidadePuxada)
        end
    end
end)

-- =============================================================================
-- 6. CRIANDO A JANELA DO RAYFIELD UI (TUDO NA MESMA ABA)
-- =============================================================================
local Window = Rayfield:CreateWindow({
   Name = "Menu Completo",
   LoadingTitle = "Iniciando Engine...",
   LoadingSubtitle = "Tudo em Um",
   ConfigurationSaving = { Enabled = false },
   Discord = { Enabled = false },
   KeySystem = false
})

local TabPrincipal = Window:CreateTab("Controles", 4483362458)

-- SEÇÃO DE COMBATE
TabPrincipal:CreateSection("Aimbot & Campo de Visão")

TabPrincipal:CreateToggle({
   Name = "Ativar Círculo e Grudar Mira",
   CurrentValue = false,
   Flag = "ToggleAimbot",
   Callback = function(Value)
       AimbotAtivado = Value
       Circulo.Visible = Value 
   end,
})

TabPrincipal:CreateDropdown({
   Name = "Escolher Tamanho",
   Options = {"10", "20", "30", "40", "50", "60", "70", "80", "90", "100"},
   CurrentOption = {"50"},
   MultipleOptions = false,
   Flag = "DropdownTamanho",
   Callback = function(Option)
       local valorNumerico = tonumber(Option[1])
       if valorNumerico then
           alterarTamanho(valorNumerico) 
       end
   end,
})

-- SEÇÃO VISUAL (NA MESMA ABA)
TabPrincipal:CreateSection("Visuais")

TabPrincipal:CreateToggle({
   Name = "Ativar ESP (Ver Inimigos Vermelhos)",
   CurrentValue = false,
   Flag = "ToggleESP",
   Callback = function(Value)
       EspAtivado = Value
       for _, hl in pairs(HighlightsExistentes) do
           hl.Enabled = EspAtivado
       end
   end,
})
