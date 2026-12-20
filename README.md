local D=getgenv().antony
if not D then return warn("Rode a Parte 1 primeiro!") end

local Win,N,CH,HRP,Chat,LP,W,L,RS,U,SS,TS,R=D.Win,D.N,D.CH,D.HRP,D.Chat,D.LP,D.W,D.L,D.RS,D.U,D.SS,D.TS,D.R

local T2=Win:CreateTab("Zoeira",4483362458)
T2:CreateSection("Músicas / Memes / Jogos")

local Msc=nil local Vol=2 local Loop=true
local Tracks={
    ["Nenhum"]=0,
    ["Meme - Taco"]=9046858634,
    ["Meme - Rickroll"]=5153034934,
    ["Meme - Bass"]=1837841026,
    ["Meme - Bruh"]=2750677752,
    ["Jogo - Suspense"]=6792363199,
    ["Jogo - Synth"]=142376088,
    ["Jogo - Undertale"]=7070908631,
    ["Piano"]=1848354536
}
local TrList={} for k,_ in pairs(Tracks) do table.insert(TrList,k) end table.sort(TrList)

local function StopM()
    if Msc then pcall(function() Msc:Stop(); Msc:Destroy() end); Msc=nil end
end

local function PlayM(id,label)
    StopM()
    if not id or id<=0 then return N("Música","Parada.") end
    local s=Instance.new("Sound")
    s.Name="antony_Music"; s.SoundId="rbxassetid://"..tostring(id); s.Volume=Vol; s.Looped=Loop; s.Parent=SS
    Msc=s
    if not pcall(function() SS:PlayLocalSound(s) end) then pcall(function() s:Play() end) end
    N("Música","Tocando: "..tostring(label or id))
end

T2:CreateDropdown({Name="Escolher Música",Options=TrList,CurrentOption={"Nenhum"},MultipleOptions=false,Callback=function(o)
    local k=type(o)=="table" and o[1] or o; local id=Tracks[k]; if id then PlayM(id,k) end
end})

local CustomM=""
T2:CreateInput({Name="ID Personalizado",PlaceholderText="ID numérico",RemoveTextAfterFocusLost=false,Callback=function(t) CustomM=t end})
T2:CreateButton({Name="Tocar ID",Callback=function()
    local id=tonumber(CustomM); if not id then return N("Música","ID inválido.") end
    PlayM(id,"Custom "..id)
end})

T2:CreateSlider({Name="Volume",Range={0,10},Increment=0.5,Suffix="",CurrentValue=2,Callback=function(v) Vol=v; if Msc then Msc.Volume=v end end})
T2:CreateToggle({Name="Loop",CurrentValue=true,Callback=function(s) Loop=s; if Msc then Msc.Looped=s end end})
T2:CreateButton({Name="Parar Música",Callback=function() StopM(); N("Música","Parada.") end})

T2:CreateButton({Name="Tentar Áudio Global",Callback=function()
    local id=tonumber(CustomM); if not id then return N("Global","Coloque ID primeiro.") end
    local ok=false
    for _,o in ipairs(R:GetDescendants()) do
        if o:IsA("RemoteEvent") then
            local n=o.Name:lower()
            if n:find("radio") or n:find("music") or n:find("sound") or n:find("boombox") then
                pcall(function() o:FireServer(id) end); ok=true; break
            end
        end
    end
    N("Global",ok and "Enviado pelos remotes." or "Sem remote; use rádio do jogo.")
end})

T2:CreateSection("Letreiro na Cabeça")
local HG=false local HT="antonybydiaz" local HB=nil local HL=nil

local function UpdHB()
    local h=CH() and CH():FindFirstChild("Head")
    if not h then return end
    if not HG then
        if HB then pcall(function() HB:Destroy() end); HB=nil; HL=nil end
        return
    end
    if not HB or HB.Parent~=h then
        if HB then pcall(function() HB:Destroy() end) end
        HB=Instance.new("BillboardGui")
        HB.Name="antony_HB"; HB.Size=UDim2.new(0,260,0,70); HB.StudsOffset=Vector3.new(0,3,0); HB.AlwaysOnTop=true; HB.Parent=h
        HL=Instance.new("TextLabel")
        HL.Size=UDim2.new(1,0,1,0); HL.BackgroundTransparency=0.35; HL.BackgroundColor3=Color3.new(0,0,0)
        HL.TextColor3=Color3.fromRGB(0,255,255); HL.TextScaled=true; HL.Font=Enum.Font.GothamBlack; HL.Text=HT; HL.Parent=HB
    elseif HL then HL.Text=HT end
end

T2:CreateToggle({Name="Ativar Letreiro",CurrentValue=false,Callback=function(s) HG=s; UpdHB() end})
T2:CreateInput({Name="Texto Letreiro",PlaceholderText="Texto...",RemoveTextAfterFocusLost=false,Callback=function(t) HT=(t~="" and t or "antonybydiaz"); UpdHB() end})

local GT=""
T2:CreateInput({Name="Texto Global Chat",PlaceholderText="Ex: antonybydiaz!",RemoveTextAfterFocusLost=false,Callback=function(t) GT=t end})
T2:CreateButton({Name="Enviar no Chat Global",Callback=function()
    if GT=="" then return N("Chat","Digite texto.") end
    Chat(GT)
end})

local T3=Win:CreateTab("Movimento",4483362458)
local Spd=16 local Jmp=50 local FlyOn=false local NoClip=false local InfJmp=false

local function ApplyStats()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then hum.WalkSpeed=Spd; hum.UseJumpPower=true; hum.JumpPower=Jmp end
end

LP.CharacterAdded:Connect(function()
    task.wait(1); ApplyStats()
    if HG then task.wait(0.5); UpdHB() end
end)

RS.Heartbeat:Connect(function()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then
        if hum.WalkSpeed~=Spd then hum.WalkSpeed=Spd end
        if hum.UseJumpPower and hum.JumpPower~=Jmp then hum.JumpPower=Jmp end
    end
end)

T3:CreateSlider({Name="WalkSpeed",Range={16,250},Increment=1,Suffix="",CurrentValue=16,Callback=function(v) Spd=v; ApplyStats() end})
T3:CreateSlider({Name="JumpPower",Range={50,300},Increment=1,Suffix="",CurrentValue=50,Callback=function(v) Jmp=v; ApplyStats() end})

local FBV,FlyingBG,FConn
local function StopFly()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand=false end
    if FConn then FConn:Disconnect(); FConn=nil end
    if FBV then FBV:Destroy(); FBV=nil end
    if FlyingBG then FlyingBG:Destroy(); FlyingBG=nil end
end

local function StartFly()
    local c=CH(); local h=c and c:FindFirstChild("HumanoidRootPart"); local hum=c and c:FindFirstChildOfClass("Humanoid")
    if not h or not hum then return end
    hum.PlatformStand=true
    FBV=Instance.new("BodyVelocity"); FBV.MaxForce=Vector3.new(math.huge,math.huge,math.huge); FBV.Velocity=Vector3.new(0,0,0); FBV.Parent=h
    FlyingBG=Instance.new("BodyGyro"); FlyingBG.MaxTorque=Vector3.new(math.huge,math.huge,math.huge); FlyingBG.P=10000; FlyingBG.CFrame=h.CFrame; FlyingBG.Parent=h
    FConn=RS.RenderStepped:Connect(function()
        local cam=W.CurrentCamera; if not cam then return end
        local m=Vector3.new(0,0,0)
        if U:IsKeyDown(Enum.KeyCode.W) then m+=cam.CFrame.LookVector end
        if U:IsKeyDown(Enum.KeyCode.S) then m-=cam.CFrame.LookVector end
        if U:IsKeyDown(Enum.KeyCode.A) then m-=cam.CFrame.RightVector end
        if U:IsKeyDown(Enum.KeyCode.D) then m+=cam.CFrame.RightVector end
        if U:IsKeyDown(Enum.KeyCode.Space) then m+=Vector3.new(0,1,0) end
        if U:IsKeyDown(Enum.KeyCode.LeftShift) then m-=Vector3.new(0,1,0) end
        if hum.MoveDirection.Magnitude>0 then m+=(cam.CFrame.LookVector*hum.MoveDirection.Z)+(cam.CFrame.RightVector*hum.MoveDirection.X) end
        if FBV and FlyingBG then FBV.Velocity=m*(Spd+20); FlyingBG.CFrame=cam.CFrame end
    end)
end

T3:CreateToggle({Name="Fly (Voo)",CurrentValue=false,Callback=function(s) FlyOn=s; if s then StartFly() else StopFly() end end})

local NCConn
T3:CreateToggle({Name="Noclip",CurrentValue=false,Callback=function(s)
    NoClip=s
    if s then
        if not NCConn then
            NCConn=RS.Stepped:Connect(function()
                if not NoClip then return end
                local c=CH(); if c then for _,v in ipairs(c:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide=false end end end
            end)
        end
    else
        if NCConn then NCConn:Disconnect(); NCConn=nil end
        local c=CH(); if c then for _,v in ipairs(c:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide=true end end end
    end
end})

U.JumpRequest:Connect(function()
    if InfJmp then
        local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)
T3:CreateToggle({Name="Pulo Infinito",CurrentValue=false,Callback=function(s) InfJmp=s end})

local T4=Win:CreateTab("Visual",4483362458)
local Cam=W.CurrentCamera
local DefFOV=Cam and Cam.FieldOfView or 70
local FOVv=DefFOV

RS.Heartbeat:Connect(function()
    local c=W.CurrentCamera
    if c and math.abs(c.FieldOfView-FOVv)>0.5 then c.FieldOfView=FOVv end
end)

T4:CreateSlider({Name="FOV",Range={40,240},Increment=1,Suffix="°",CurrentValue=DefFOV,Callback=function(v)
    FOVv=v; local c=W.CurrentCamera; if c then c.FieldOfView=v end
end})
T4:CreateButton({Name="Resetar FOV",Callback=function() FOVv=DefFOV; local c=W.CurrentCamera; if c then c.FieldOfView=DefFOV end; N("Visual","FOV resetado.") end})

local FBS=nil local FOn=false
T4:CreateToggle({Name="Fullbright",CurrentValue=false,Callback=function(s)
    FOn=s
    if s then
        if not FBS then FBS={Brightness=L.Brightness,ClockTime=L.ClockTime,Ambient=L.Ambient,OutdoorAmbient=L.OutdoorAmbient,FogEnd=L.FogEnd,GlobalShadows=L.GlobalShadows} end
        L.Brightness=3; L.ClockTime=14; L.Ambient=Color3.fromRGB(175,175,175); L.OutdoorAmbient=Color3.fromRGB(175,175,175); L.FogEnd=100000; L.GlobalShadows=false
    elseif FBS then
        for k,v in pairs(FBS) do pcall(function() L[k]=v end) end; FBS=nil
    end
end})
T4:CreateToggle({Name="Sem Sombras",CurrentValue=false,Callback=function(s) pcall(function() L.GlobalShadows=not s end) end})

N("antonybydiaz","Parte 2 carregada! Script 100% pronto.",5)
local P=game:GetService("Players")
local W=game:GetService("Workspace")
local L=game:GetService("Lighting")
local RS=game:GetService("RunService")
local U=game:GetService("UserInputService")
local SS=game:GetService("SoundService")
local TS=game:GetService("TeleportService")
local TC=game:GetService("TextChatService")
local R=game:GetService("ReplicatedStorage")
local LP=P.LocalPlayer

local Rayfield=loadstring(game:HttpGet("https://sirius.menu/rayfield"))()
local function N(t,c,d) Rayfield:Notify({Title="antonybydiaz",Content=tostring(c or ""),Duration=d or 3}) end
local function FO(o) return type(o)=="table" and o[1] or o end
local function CH() return LP.Character end
local function HRP() local c=CH(); return c and c:FindFirstChild("HumanoidRootPart") end

local Win=Rayfield:CreateWindow({
    Name="antonybydiaz",
    LoadingTitle="antonybydiaz • Brookhaven",
    LoadingSubtitle="Carregando...",
    ConfigurationSaving={Enabled=false},
    KeySystem=false
})

local function Chat(msg)
    local ok,res=pcall(function()
        if TC.ChatVersion==Enum.ChatVersion.TextChatService then
            local ch=TC:FindFirstChild("TextChannels")
            local g=ch and (ch:FindFirstChild("RBXGeneral") or ch:GetChildren()[1])
            if g then g:SendAsync(msg); return true end
        else
            local ev=R:FindFirstChild("DefaultChatSystemChatEvents")
            local s=ev and ev:FindFirstChild("SayMessageRequest")
            if s then s:FireServer(msg,"All"); return true end
        end
        return false
    end)
    N("Chat",(ok and res) and "Enviado para todos." or "Bloqueado/rate limit.")
end

local T1=Win:CreateTab("Principal",4483362458)
T1:CreateSection("Veículos (Brookhaven)")

local function Unseat()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then pcall(function() hum.Sit=false; hum.Jump=true end) end
end

local VCache={}
local scanning=false

local function ValidV(m)
    if not m or not m:IsA("Model") then return nil end
    if m.Parent~=W and not m.Parent:IsA("Folder") then return nil end
    if P:GetPlayerFromCharacter(m) or m:FindFirstChildOfClass("Humanoid") then return nil end
    local vs=m:FindFirstChildWhichIsA("VehicleSeat")
    if not vs or vs.Anchored then return nil end
    local nm=m.Name:lower()
    if nm:find("house") or nm:find("arcade") or nm:find("build") or nm:find("door") or nm:find("chair") or nm:find("sofa") or nm:find("bed") or nm:find("gate") then return nil end
    local pc,un=0,0
    local mn=Vector3.new(1e9,1e9,1e9)
    local mx=Vector3.new(-1e9,-1e9,-1e9)
    for _,d in ipairs(m:GetDescendants()) do
        if d:IsA("BasePart") then
            pc+=1
            if pc>250 then return nil end
            if not d.Anchored then un+=1 end
            local p=d.Position
            mn=Vector3.new(math.min(mn.X,p.X),math.min(mn.Y,p.Y),math.min(mn.Z,p.Z))
            mx=Vector3.new(math.max(mx.X,p.X),math.max(mx.Y,p.Y),math.max(mx.Z,p.Z))
        end
    end
    if pc<5 or un<2 then return nil end
    local sz=mx-mn
    if math.max(sz.X,sz.Y,sz.Z)>60 then return nil end
    local wheel=false
    for _,d in ipairs(m:GetDescendants()) do
        if d:IsA("BasePart") then
            local dn=d.Name:lower()
            if dn:find("wheel") or dn:find("tire") then wheel=true; break end
        end
    end
    local key=nm:find("car") or nm:find("jeep") or nm:find("moto") or nm:find("truck") or nm:find("van") or nm:find("bus") or nm:find("bike") or nm:find("taxi") or nm:find("sport") or nm:find("sedan") or nm:find("suv") or nm:find("boat") or nm:find("heli") or nm:find("police") or nm:find("ambulance")
    local vsn=vs.Name:lower()
    if not (wheel or key or vsn:find("drive") or vsn:find("vehicle")) then return nil end
    return vs
end

local function ScanVehs(cb)
    if scanning then return end
    scanning=true
    N("Carros","Escaneando...")
    task.spawn(function()
        table.clear(VCache)
        local stack={W}
        local n=0
        while #stack>0 do
            local o=table.remove(stack)
            if o==W or o:IsA("Folder") then
                for _,ch in ipairs(o:GetChildren()) do table.insert(stack,ch) end
            elseif o:IsA("Model") then
                if ValidV(o) then table.insert(VCache,o) end
            end
            n+=1
            if n%150==0 then task.wait() end
        end
        scanning=false
        N("Carros","Encontrados: "..#VCache)
        if cb then cb() end
    end)
end

local function GetVehs()
    local t={}
    local h=HRP()
    local hp=h and h.Position or Vector3.new()
    local myHum=CH() and CH():FindFirstChildOfClass("Humanoid")
    for _,m in ipairs(VCache) do
        if m.Parent then
            local vs=ValidV(m)
            if vs and (not vs.Occupant or vs.Occupant==myHum) then
                table.insert(t,{m=m,s=vs,d=(vs.Position-hp).Magnitude})
            end
        end
    end
    table.sort(t,function(a,b) return a.d<b.d end)
    return t
end

local function MoveVeh(m,off)
    if not m or not m.Parent then return false end
    local h=HRP(); if not h then return false end
    local vs=ValidV(m); if not vs then return false end
    m.PrimaryPart=vs
    for _,v in ipairs(m:GetDescendants()) do
        if v:IsA("BasePart") and not v.Anchored then
            pcall(function() v:SetNetworkOwner(LP) end)
        end
    end
    local cf=h.CFrame*off
    local ok=pcall(function() m:PivotTo(cf) end)
    if not ok then pcall(function() vs.CFrame=cf end) end
    for _,v in ipairs(m:GetDescendants()) do
        if v:IsA("BasePart") and not v.Anchored then
            pcall(function()
                v.AssemblyLinearVelocity=Vector3.new()
                v.AssemblyAngularVelocity=Vector3.new()
            end)
        end
    end
    return ok
end

local VehMap={}
local VehDrop
local function RefreshDrop()
    local list=GetVehs()
    local opts={}
    VehMap={}
    for i,d in ipairs(list) do
        if i>30 then break end
        local label=d.m.Name.." | "..math.floor(d.d).."m (#"..i..")"
        table.insert(opts,label)
        VehMap[label]=d.m
    end
    if #opts==0 then opts={"Nenhum carro livre"} end
    pcall(function() VehDrop:Refresh(opts,opts[1]) end)
end

local function EnsureScan(cb)
    if #VCache==0 then ScanVehs(cb) else cb() end
end

local HeldCar=nil
local HeldOff=CFrame.new(0,2.5,-18)
local HoldOn=false

local function DoPull(m)
    if not m or not m.Parent then return N("Carro","Carro inválido.") end
    Unseat()
    local ok=MoveVeh(m,HeldOff)
    HeldCar=m
    task.wait(0.12)
    Unseat()
    if ok then N("Carro","Puxado: "..m.Name) else N("Carro","Não foi possível puxar.") end
end

VehDrop=T1:CreateDropdown({Name="Lista de Carros",Options={"Clique em Escanear"},CurrentOption={"Clique em Escanear"},MultipleOptions=false,Callback=function() end})

T1:CreateButton({Name="Escanear Carros",Callback=function() ScanVehs(RefreshDrop) end})

T1:CreateButton({Name="Puxar Carro Mais Próximo",Callback=function()
    Unseat()
    EnsureScan(function()
        local list=GetVehs()
        if #list==0 then return N("Carro","Nenhum carro livre.") end
        DoPull(list[1].m)
        RefreshDrop()
    end)
end})

T1:CreateButton({Name="Puxar Carro Selecionado",Callback=function()
    local sel=VehDrop.CurrentOption
    sel=type(sel)=="table" and sel[1] or sel
    local m=VehMap[sel]
    if not m or not m.Parent then return N("Carro","Escaneie e escolha um carro.") end
    DoPull(m)
end})

local CarQ=""
T1:CreateInput({Name="Carro por Nome ou Nº",PlaceholderText="Ex: Jeep ou 1",RemoveTextAfterFocusLost=false,Callback=function(t) CarQ=t end})

T1:CreateButton({Name="Puxar por Nome/Nº",Callback=function()
    if CarQ=="" then return N("Carro","Digite nome ou número.") end
    Unseat()
    EnsureScan(function()
        local list=GetVehs()
        local num=tonumber(CarQ)
        local m=nil
        if num and list[num] then m=list[num].m
        else
            local q=CarQ:lower()
            for _,d in ipairs(list) do
                if d.m.Name:lower():find(q,1,true) then m=d.m; break end
            end
        end
        if not m then return N("Carro","Não encontrado.") end
        DoPull(m)
        RefreshDrop()
    end)
end})

T1:CreateButton({Name="Puxar Todos os Carros (até 6)",Callback=function()
    Unseat()
    EnsureScan(function()
        local list=GetVehs()
        local h=HRP(); if not h then return end
        local count=0
        for i,d in ipairs(list) do
            if i>6 then break end
            local row=math.floor((i-1)/3)
            local col=(i-1)%3
            MoveVeh(d.m,CFrame.new((col-1)*13,2.5,-22-row*15))
            count+=1
        end
        N("Carros","Puxados: "..count)
    end)
end})

local HoldToggle
HoldToggle=T1:CreateToggle({Name="Segurar Carro (Anti-Reset)",CurrentValue=false,Callback=function(s)
    HoldOn=s
    if not s then HeldCar=nil end
end})

T1:CreateButton({Name="Parar de Segurar Carro",Callback=function()
    HoldOn=false
    HeldCar=nil
    pcall(function() HoldToggle:Set(false) end)
    N("Carro","Segurar desligado.")
end})

task.spawn(function()
    while true do
        task.wait(0.3)
        if HoldOn and HeldCar and HeldCar.Parent then
            local vs=HeldCar:FindFirstChildWhichIsA("VehicleSeat")
            local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
            if vs and hum and vs.Occupant~=hum then
                local h=HRP()
                if h then pcall(function() HeldCar:PivotTo(h.CFrame*HeldOff) end) end
            else
                HeldCar=nil
            end
        end
    end
end)

T1:CreateSection("Teleportes")
local TPs={["Spawn"]="spawnlocation",["Escola"]="school",["Hospital"]="hospital",["Banco"]="bank",["Delegacia"]="police",["Loja"]="store",["Praia"]="beach",["Parque"]="park"}
local TPList={} for k,_ in pairs(TPs) do table.insert(TPList,k) end table.sort(TPList)

local function TP(kw)
    local c,h=CH(),HRP(); if not c or not h then return end
    if kw=="spawnlocation" then
        local s=W:FindFirstChildOfClass("SpawnLocation")
        if s then c:PivotTo(s.CFrame+Vector3.new(0,5,0)); return N("TP","Spawn") end
    end
    for _,o in ipairs(W:GetDescendants()) do
        if o:IsA("BasePart") and o.Name:lower():find(kw) then
            c:PivotTo(CFrame.new(o.Position+Vector3.new(0,5,0)))
            return N("TP","Indo: "..o.Name)
        end
    end
    N("TP","Não encontrado.")
end

T1:CreateDropdown({Name="Local de TP",Options=TPList,CurrentOption={"Spawn"},MultipleOptions=false,Callback=function(o)
    local k=TPs[FO(o)]; if k then TP(k) end
end})

T1:CreateSection("Admin / Chat")
T1:CreateButton({Name="Anunciar: Sou Admin",Callback=function() Chat("[ADMIN] "..LP.DisplayName.." é admin do servidor!") end})
T1:CreateButton({Name="Anunciar: Reinício em 1 min",Callback=function() Chat("[ADMIN] Servidor reinicia em 1 minuto!") end})
local AdmMsg=""
T1:CreateInput({Name="Mensagem Admin",PlaceholderText="Digite...",RemoveTextAfterFocusLost=false,Callback=function(t) AdmMsg=t end})
T1:CreateButton({Name="Enviar Msg Admin",Callback=function()
    if AdmMsg=="" then return N("Admin","Digite algo.") end
    Chat("[ADMIN] "..AdmMsg)
end})

T1:CreateSection("Utilidades")
local AA=false
T1:CreateToggle({Name="Anti-AFK",CurrentValue=false,Callback=function(s) AA=s end})
T1:CreateButton({Name="Resetar Personagem",Callback=function()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then hum.Health=0; N("Reset","Feito.") end
end})
T1:CreateButton({Name="Rejoin",Callback=function() N("Rejoin","Reconectando...") TS:Teleport(game.PlaceId,LP) end})

task.spawn(function()
    while true do
        task.wait(60)
        if AA then
            pcall(function() local c=W.CurrentCamera; if c then c.CFrame=c.CFrame*CFrame.Angles(0,math.rad(1),0) end end)
            pcall(function() local v=game:GetService("VirtualUser"); if v then v:CaptureController(); v:ClickButton2(Vector2.new()) end end)
        end
    end
end)

getgenv().antony={Win=Win,N=N,CH=CH,HRP=HRP,Chat=Chat,LP=LP,W=W,L=L,RS=RS,U=U,SS=SS,TS=TS,R=R}
N("antonybydiaz","Parte 1 carregada. Rode a Parte 2.",4)
local D=getgenv().antony
if not D then return warn("Rode a Parte 1 primeiro!") end

local Win,N,CH,HRP,Chat,LP,W,L,RS,U,SS,TS,R=D.Win,D.N,D.CH,D.HRP,D.Chat,D.LP,D.W,D.L,D.RS,D.U,D.SS,D.TS,D.R

local T2=Win:CreateTab("Zoeira",4483362458)
T2:CreateSection("Músicas / Memes / Jogos")

local Msc=nil local Vol=2 local Loop=true
local Tracks={
    ["Nenhum"]=0,
    ["Meme - Taco"]=9046858634,
    ["Meme - Rickroll"]=5153034934,
    ["Meme - Bass"]=1837841026,
    ["Meme - Bruh"]=2750677752,
    ["Jogo - Suspense"]=6792363199,
    ["Jogo - Synth"]=142376088,
    ["Jogo - Undertale"]=7070908631,
    ["Piano"]=1848354536
}
local TrList={} for k,_ in pairs(Tracks) do table.insert(TrList,k) end table.sort(TrList)

local function StopM()
    if Msc then pcall(function() Msc:Stop(); Msc:Destroy() end); Msc=nil end
end

local function PlayM(id,label)
    StopM()
    if not id or id<=0 then return N("Música","Parada.") end
    local s=Instance.new("Sound")
    s.Name="antony_Music"; s.SoundId="rbxassetid://"..tostring(id); s.Volume=Vol; s.Looped=Loop; s.Parent=SS
    Msc=s
    if not pcall(function() SS:PlayLocalSound(s) end) then pcall(function() s:Play() end) end
    N("Música","Tocando: "..tostring(label or id))
end

T2:CreateDropdown({Name="Escolher Música",Options=TrList,CurrentOption={"Nenhum"},MultipleOptions=false,Callback=function(o)
    local k=type(o)=="table" and o[1] or o; local id=Tracks[k]; if id then PlayM(id,k) end
end})

local CustomM=""
T2:CreateInput({Name="ID Personalizado",PlaceholderText="ID numérico",RemoveTextAfterFocusLost=false,Callback=function(t) CustomM=t end})
T2:CreateButton({Name="Tocar ID",Callback=function()
    local id=tonumber(CustomM); if not id then return N("Música","ID inválido.") end
    PlayM(id,"Custom "..id)
end})

T2:CreateSlider({Name="Volume",Range={0,10},Increment=0.5,Suffix="",CurrentValue=2,Callback=function(v) Vol=v; if Msc then Msc.Volume=v end end})
T2:CreateToggle({Name="Loop",CurrentValue=true,Callback=function(s) Loop=s; if Msc then Msc.Looped=s end end})
T2:CreateButton({Name="Parar Música",Callback=function() StopM(); N("Música","Parada.") end})

T2:CreateButton({Name="Tentar Áudio Global",Callback=function()
    local id=tonumber(CustomM); if not id then return N("Global","Coloque ID primeiro.") end
    local ok=false
    for _,o in ipairs(R:GetDescendants()) do
        if o:IsA("RemoteEvent") then
            local n=o.Name:lower()
            if n:find("radio") or n:find("music") or n:find("sound") or n:find("boombox") then
                pcall(function() o:FireServer(id) end); ok=true; break
            end
        end
    end
    N("Global",ok and "Enviado pelos remotes." or "Sem remote; use rádio do jogo.")
end})

T2:CreateSection("Letreiro na Cabeça")
local HG=false local HT="antonybydiaz" local HB=nil local HL=nil

local function UpdHB()
    local h=CH() and CH():FindFirstChild("Head")
    if not h then return end
    if not HG then
        if HB then pcall(function() HB:Destroy() end); HB=nil; HL=nil end
        return
    end
    if not HB or HB.Parent~=h then
        if HB then pcall(function() HB:Destroy() end) end
        HB=Instance.new("BillboardGui")
        HB.Name="antony_HB"; HB.Size=UDim2.new(0,260,0,70); HB.StudsOffset=Vector3.new(0,3,0); HB.AlwaysOnTop=true; HB.Parent=h
        HL=Instance.new("TextLabel")
        HL.Size=UDim2.new(1,0,1,0); HL.BackgroundTransparency=0.35; HL.BackgroundColor3=Color3.new(0,0,0)
        HL.TextColor3=Color3.fromRGB(0,255,255); HL.TextScaled=true; HL.Font=Enum.Font.GothamBlack; HL.Text=HT; HL.Parent=HB
    elseif HL then HL.Text=HT end
end

T2:CreateToggle({Name="Ativar Letreiro",CurrentValue=false,Callback=function(s) HG=s; UpdHB() end})
T2:CreateInput({Name="Texto Letreiro",PlaceholderText="Texto...",RemoveTextAfterFocusLost=false,Callback=function(t) HT=(t~="" and t or "antonybydiaz"); UpdHB() end})

local GT=""
T2:CreateInput({Name="Texto Global Chat",PlaceholderText="Ex: antonybydiaz!",RemoveTextAfterFocusLost=false,Callback=function(t) GT=t end})
T2:CreateButton({Name="Enviar no Chat Global",Callback=function()
    if GT=="" then return N("Chat","Digite texto.") end
    Chat(GT)
end})

local T3=Win:CreateTab("Movimento",4483362458)
local Spd=16 local Jmp=50 local FlyOn=false local NoClip=false local InfJmp=false

local function ApplyStats()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then hum.WalkSpeed=Spd; hum.UseJumpPower=true; hum.JumpPower=Jmp end
end

LP.CharacterAdded:Connect(function()
    task.wait(1); ApplyStats()
    if HG then task.wait(0.5); UpdHB() end
end)

RS.Heartbeat:Connect(function()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then
        if hum.WalkSpeed~=Spd then hum.WalkSpeed=Spd end
        if hum.UseJumpPower and hum.JumpPower~=Jmp then hum.JumpPower=Jmp end
    end
end)

T3:CreateSlider({Name="WalkSpeed",Range={16,250},Increment=1,Suffix="",CurrentValue=16,Callback=function(v) Spd=v; ApplyStats() end})
T3:CreateSlider({Name="JumpPower",Range={50,300},Increment=1,Suffix="",CurrentValue=50,Callback=function(v) Jmp=v; ApplyStats() end})

local FBV,FlyingBG,FConn
local function StopFly()
    local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
    if hum then hum.PlatformStand=false end
    if FConn then FConn:Disconnect(); FConn=nil end
    if FBV then FBV:Destroy(); FBV=nil end
    if FlyingBG then FlyingBG:Destroy(); FlyingBG=nil end
end

local function StartFly()
    local c=CH(); local h=c and c:FindFirstChild("HumanoidRootPart"); local hum=c and c:FindFirstChildOfClass("Humanoid")
    if not h or not hum then return end
    hum.PlatformStand=true
    FBV=Instance.new("BodyVelocity"); FBV.MaxForce=Vector3.new(math.huge,math.huge,math.huge); FBV.Velocity=Vector3.new(0,0,0); FBV.Parent=h
    FlyingBG=Instance.new("BodyGyro"); FlyingBG.MaxTorque=Vector3.new(math.huge,math.huge,math.huge); FlyingBG.P=10000; FlyingBG.CFrame=h.CFrame; FlyingBG.Parent=h
    FConn=RS.RenderStepped:Connect(function()
        local cam=W.CurrentCamera; if not cam then return end
        local m=Vector3.new(0,0,0)
        if U:IsKeyDown(Enum.KeyCode.W) then m+=cam.CFrame.LookVector end
        if U:IsKeyDown(Enum.KeyCode.S) then m-=cam.CFrame.LookVector end
        if U:IsKeyDown(Enum.KeyCode.A) then m-=cam.CFrame.RightVector end
        if U:IsKeyDown(Enum.KeyCode.D) then m+=cam.CFrame.RightVector end
        if U:IsKeyDown(Enum.KeyCode.Space) then m+=Vector3.new(0,1,0) end
        if U:IsKeyDown(Enum.KeyCode.LeftShift) then m-=Vector3.new(0,1,0) end
        if hum.MoveDirection.Magnitude>0 then m+=(cam.CFrame.LookVector*hum.MoveDirection.Z)+(cam.CFrame.RightVector*hum.MoveDirection.X) end
        if FBV and FlyingBG then FBV.Velocity=m*(Spd+20); FlyingBG.CFrame=cam.CFrame end
    end)
end

T3:CreateToggle({Name="Fly (Voo)",CurrentValue=false,Callback=function(s) FlyOn=s; if s then StartFly() else StopFly() end end})

local NCConn
T3:CreateToggle({Name="Noclip",CurrentValue=false,Callback=function(s)
    NoClip=s
    if s then
        if not NCConn then
            NCConn=RS.Stepped:Connect(function()
                if not NoClip then return end
                local c=CH(); if c then for _,v in ipairs(c:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide=false end end end
            end)
        end
    else
        if NCConn then NCConn:Disconnect(); NCConn=nil end
        local c=CH(); if c then for _,v in ipairs(c:GetDescendants()) do if v:IsA("BasePart") then v.CanCollide=true end end end
    end
end})

U.JumpRequest:Connect(function()
    if InfJmp then
        local hum=CH() and CH():FindFirstChildOfClass("Humanoid")
        if hum then hum:ChangeState(Enum.HumanoidStateType.Jumping) end
    end
end)
T3:CreateToggle({Name="Pulo Infinito",CurrentValue=false,Callback=function(s) InfJmp=s end})

local T4=Win:CreateTab("Visual",4483362458)
local Cam=W.CurrentCamera
local DefFOV=Cam and Cam.FieldOfView or 70
local FOVv=DefFOV

RS.Heartbeat:Connect(function()
    local c=W.CurrentCamera
    if c and math.abs(c.FieldOfView-FOVv)>0.5 then c.FieldOfView=FOVv end
end)

T4:CreateSlider({Name="FOV",Range={40,240},Increment=1,Suffix="°",CurrentValue=DefFOV,Callback=function(v)
    FOVv=v; local c=W.CurrentCamera; if c then c.FieldOfView=v end
end})
T4:CreateButton({Name="Resetar FOV",Callback=function() FOVv=DefFOV; local c=W.CurrentCamera; if c then c.FieldOfView=DefFOV end; N("Visual","FOV resetado.") end})

local FBS=nil local FOn=false
T4:CreateToggle({Name="Fullbright",CurrentValue=false,Callback=function(s)
    FOn=s
    if s then
        if not FBS then FBS={Brightness=L.Brightness,ClockTime=L.ClockTime,Ambient=L.Ambient,OutdoorAmbient=L.OutdoorAmbient,FogEnd=L.FogEnd,GlobalShadows=L.GlobalShadows} end
        L.Brightness=3; L.ClockTime=14; L.Ambient=Color3.fromRGB(175,175,175); L.OutdoorAmbient=Color3.fromRGB(175,175,175); L.FogEnd=100000; L.GlobalShadows=false
    elseif FBS then
        for k,v in pairs(FBS) do pcall(function() L[k]=v end) end; FBS=nil
    end
end})
T4:CreateToggle({Name="Sem Sombras",CurrentValue=false,Callback=function(s) pcall(function() L.GlobalShadows=not s end) end})

N("antonybydiaz","Parte 2 carregada! Script 100% pronto.",5)
