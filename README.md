
-- ADMIN PANEL FREE | KEY SYSTEM
-- Mobile / Delta Executor

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local CoreGui = game:GetService("CoreGui")

local KEY = "CHAVEKEY🔑SCRIPTADMINPAINELFREE"
local LINK = "https://rekonise.com/painel-adm-free-key-v0rdg"

local LOADSTRING = 'loadstring(game:HttpGet("https://raw.githubusercontent.com/lregisneves-crypto/Painel-adm/main/README.md"))()'

pcall(function()
    local old = CoreGui:FindFirstChild("AdminKeySystem")
    if old then old:Destroy() end
end)

local gui = Instance.new("ScreenGui")
gui.Name = "AdminKeySystem"
gui.ResetOnSpawn = false
gui.Parent = CoreGui

local function corner(obj)
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 9)
    c.Parent = obj
end

local function stroke(obj)
    local s = Instance.new("UIStroke")
    s.Color = Color3.fromRGB(130, 55, 220)
    s.Thickness = 1.5
    s.Parent = obj
end

local function createPanel(size)
    local f = Instance.new("Frame")
    f.Size = size
    f.Position = UDim2.new(0.5, -size.X.Offset/2, 0.5, -size.Y.Offset/2)
    f.BackgroundColor3 = Color3.fromRGB(10, 10, 10)
    f.BorderSizePixel = 0
    f.Parent = gui
    corner(f)
    stroke(f)
    return f
end

local panel = createPanel(UDim2.fromOffset(270, 205))

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 35)
title.BackgroundTransparency = 1
title.Text = "🔑 ADMIN PANEL FREE"
title.TextColor3 = Color3.new(1,1,1)
title.Font = Enum.Font.GothamBold
title.TextSize = 15
title.Parent = panel

local input = Instance.new("TextBox")
input.Position = UDim2.fromOffset(15, 45)
input.Size = UDim2.new(1, -30, 0, 34)
input.BackgroundColor3 = Color3.fromRGB(28,28,28)
input.PlaceholderText = "Digite sua KEY..."
input.Text = ""
input.TextColor3 = Color3.new(1,1,1)
input.Font = Enum.Font.Gotham
input.TextSize = 11
input.ClearTextOnFocus = false
input.Parent = panel
corner(input)

local verify = Instance.new("TextButton")
verify.Position = UDim2.fromOffset(15, 88)
verify.Size = UDim2.new(1, -30, 0, 32)
verify.BackgroundColor3 = Color3.fromRGB(110, 45, 190)
verify.Text = "VERIFICAR KEY"
verify.TextColor3 = Color3.new(1,1,1)
verify.Font = Enum.Font.GothamBold
verify.TextSize = 12
verify.Parent = panel
corner(verify)

local linkBtn = Instance.new("TextButton")
linkBtn.Position = UDim2.fromOffset(15, 128)
linkBtn.Size = UDim2.new(1, -30, 0, 32)
linkBtn.BackgroundColor3 = Color3.fromRGB(35,35,35)
linkBtn.Text = "COPIAR LINK DO SITE"
linkBtn.TextColor3 = Color3.new(1,1,1)
linkBtn.Font = Enum.Font.GothamBold
linkBtn.TextSize = 11
linkBtn.Parent = panel
corner(linkBtn)

local status = Instance.new("TextLabel")
status.Position = UDim2.fromOffset(10, 166)
status.Size = UDim2.new(1, -20, 0, 25)
status.BackgroundTransparency = 1
status.Text = "Aguardando KEY..."
status.TextColor3 = Color3.fromRGB(170,170,170)
status.TextSize = 10
status.Font = Enum.Font.Gotham
status.Parent = panel

linkBtn.MouseButton1Click:Connect(function()
    if setclipboard then
        local ok = pcall(setclipboard, LINK)
        if ok then
            status.Text = "Link copiado!"
        else
            status.Text = "Não foi possível copiar."
        end
    else
        status.Text = "Copie o link pelo navegador."
    end
end)

local busy = false

verify.MouseButton1Click:Connect(function()
    if busy then return end

    if input.Text ~= KEY then
        status.Text = "KEY incorreta!"
        return
    end

    busy = true
    input.Visible = false
    linkBtn.Visible = false
    verify.Active = false

    for i = 16, 1, -1 do
        status.Text = "Verificando... " .. i .. "s"
        task.wait(1)
    end

    local closeTween = TweenService:Create(
        panel,
        TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.In),
        {
            Size = UDim2.fromOffset(0,0),
            BackgroundTransparency = 1
        }
    )

    closeTween:Play()
    closeTween.Completed:Wait()
    panel:Destroy()

    local result = createPanel(UDim2.fromOffset(270, 190))
    result.Size = UDim2.fromOffset(0,0)

    local openTween = TweenService:Create(
        result,
        TweenInfo.new(0.5, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
        {Size = UDim2.fromOffset(270,190)}
    )
    openTween:Play()

    local heading = Instance.new("TextLabel")
    heading.Size = UDim2.new(1,0,0,40)
    heading.BackgroundTransparency = 1
    heading.Text = "LOADSTRING LIBERADO"
    heading.TextColor3 = Color3.new(1,1,1)
    heading.Font = Enum.Font.GothamBold
    heading.TextSize = 14
    heading.Parent = result

    local code = Instance.new("TextLabel")
    code.Position = UDim2.fromOffset(12,55)
    code.Size = UDim2.new(1,-24,0,45)
    code.BackgroundColor3 = Color3.fromRGB(30,30,30)
    code.Text = string.rep("•", 30)
    code.TextColor3 = Color3.fromRGB(190,160,220)
    code.TextSize = 12
    code.Parent = result
    corner(code)

    local copy = Instance.new("TextButton")
    copy.Position = UDim2.fromOffset(12,112)
    copy.Size = UDim2.new(1,-24,0,32)
    copy.BackgroundColor3 = Color3.fromRGB(110,45,190)
    copy.Text = "COPIAR LOADSTRING"
    copy.TextColor3 = Color3.new(1,1,1)
    copy.Font = Enum.Font.GothamBold
    copy.TextSize = 12
    copy.Parent = result
    corner(copy)

    local message = Instance.new("TextLabel")
    message.Position = UDim2.fromOffset(10,150)
    message.Size = UDim2.new(1,-20,0,30)
    message.BackgroundTransparency = 1
    message.Text = "Delete o script de KEY antigo e substitua por esse."
    message.TextColor3 = Color3.fromRGB(200,200,200)
    message.TextWrapped = true
    message.Font = Enum.Font.Gotham
    message.TextSize = 9
    message.Parent = result

    copy.MouseButton1Click:Connect(function()
        if not setclipboard then
            copy.Text = "COPIA INDISPONÍVEL"
            return
        end

        local success = pcall(setclipboard, LOADSTRING)

        if success then
            copy.Text = "COPIADO COM SUCESSO!"

            task.wait(0.7)

            local fade = TweenService:Create(
                result,
                TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.In),
                {
                    Size = UDim2.fromOffset(0,0),
                    BackgroundTransparency = 1
                }
            )

            fade:Play()
            fade.Completed:Wait()
            result:Destroy()
            gui:Destroy()
        end
    end)
end)

-- Arrastar painel
local dragging = false
local dragStart
local startPosition

panel.InputBegan:Connect(function(obj)
    if obj.UserInputType == Enum.UserInputType.MouseButton1
    or obj.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = obj.Position
        startPosition = panel.Position
    end
end)

UIS.InputChanged:Connect(function(obj)
    if dragging and (
        obj.UserInputType == Enum.UserInputType.MouseMovement
        or obj.UserInputType == Enum.UserInputType.Touch
    ) then
        local delta = obj.Position - dragStart
        panel.Position = UDim2.new(
            startPosition.X.Scale,
            startPosition.X.Offset + delta.X,
            startPosition.Y.Scale,
            startPosition.Y.Offset + delta.Y
        )
    end
end)

UIS.InputEnded:Connect(function(obj)
    if obj.UserInputType == Enum.UserInputType.MouseButton1
    or obj.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end)
