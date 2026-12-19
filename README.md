# App da Cris · Calculadora, catálogo e caixa

App instalável (PWA) da Cristina Seixas · Fazendo Arte. Roda no celular, funciona sem internet e guarda os dados no próprio aparelho.

## Colocar no ar (GitHub Pages) — uma vez só

1. Em github.com, crie um repositório **público** com um nome definitivo, por exemplo `cris-app`.
   O endereço final será `https://SEU-USUARIO.github.io/cris-app/`.
   **Esse endereço não pode mudar depois**: os dados da Cris ficam guardados por endereço, e trocar o endereço zera o app dela.
2. Neste computador, na pasta `App_GitHub`:
   ```bash
   git remote add origin https://github.com/SEU-USUARIO/cris-app.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
4. Em 1 a 2 minutos o endereço abre. Teste no celular.

## Instalar no celular da Cris

- **iPhone (Safari):** abrir o endereço → botão Compartilhar → **Adicionar à Tela de Início**.
- **Android (Chrome):** abrir o endereço → menu ⋮ → **Instalar app** (ou Adicionar à tela inicial).

Instale **antes** de começar a usar de verdade. No iPhone, o app da tela inicial não enxerga o que foi digitado antes no Safari
(se for o caso: Salvar backup no Safari, instalar, Abrir backup no app).

## Atualizar (quantas vezes precisar)

```bash
cd Ceramica_Cris/Scripts
python3 gerar_app.py          # refaz App_GitHub/ com a versão nova
cd ../App_GitHub
git add -A && git commit -m "Atualização" && git push
```

Em 1 a 2 minutos o GitHub publica. No celular da Cris aparece o aviso **"Nova versão disponível · Atualizar"**; ao tocar, o app recarrega.
Os dados dela **não** são apagados na atualização.

## Regras para não perder dados

- Nunca mudar o endereço do site.
- Nunca mudar a chave `calculadora-cris-v5` no código (`CHAVE`).
- Mudanças no formato dos dados entram sempre em `migrar()`, que só acrescenta o que falta.
- O repositório é público: o código e as fotos podem ser vistos por qualquer pessoa. Os dados da Cris (caixa, vendas) **não** ficam lá, só no celular dela.

## Backup

O app avisa quando faz 7 dias sem backup (barra no topo, com "Salvar backup agora" e "Lembrar amanhã"). No celular, "Salvar backup" abre
o Compartilhar: ela envia o arquivo para o WhatsApp dela, e-mail ou Drive. Para restaurar: **Abrir backup**.
O lembrete pode ser desligado em Ajustes.
