# ᚢ Uruz

**Força. Coragem. Energia vital.**

Uruz é um app de treino de musculação (PWA) que funciona como um caderno de academia inteligente: você registra cada série, acompanha a evolução e recebe um programa montado a partir do seu objetivo, da sua rotina e das suas restrições. Funciona offline no celular e sincroniza com a nuvem quando há conexão.

<p align="center">
  <img src="docs/screenshots/3-home.webp" width="260" alt="Tela Hoje com o treino do dia">
  <img src="docs/screenshots/3-treino.webp" width="260" alt="Tela de treino com check-in de sono e energia">
  <img src="docs/screenshots/3-progresso.webp" width="260" alt="Tela de evolução e progresso">
</p>

## Como funciona

1. **Crie a conta e entre.** E-mail e senha; a sessão fica salva no aparelho.
2. **Apresentação e configuração.** Três cartões contam o que o app faz e, em seguida, 7 passos montam o seu perfil: dados básicos, objetivo (hipertrofia, força, emagrecimento ou saúde), experiência, dias e minutos por semana, local e equipamentos, consentimento de dados de saúde, restrições/lesões e o questionário **PAR-Q+**. Cada passo é salvo ao avançar, então dá para parar e continuar depois.
3. **Hoje.** A tela inicial mostra o treino do dia, a semana do mesociclo e o botão para começar.
4. **Treino.** Antes de começar, um check-in rápido (sono, energia, dor). Durante o treino você marca séries, carga, repetições e RIR, com timer de descanso.
5. **Progresso.** Peso corporal (média de 7 dias), volume semanal por séries ou tonelagem, gráficos e histórico de sessões, com exportação em CSV.

| Login | Apresentação | Objetivo | Perfil e mesociclo |
|---|---|---|---|
| <img src="docs/screenshots/0-login.webp" width="190"> | <img src="docs/screenshots/1-intro.webp" width="190"> | <img src="docs/screenshots/2-objetivo.webp" width="190"> | <img src="docs/screenshots/3-perfil.webp" width="190"> |

## Motor de treino

O app tem um motor de regras próprio em `engine/`:

- `generator.js` monta o programa a partir do perfil (objetivo, experiência, dias, tempo, equipamentos e restrições).
- `progression.js` sugere a carga de cada série com progressão pequena e frequente, sempre explicando o motivo.
- `safety.js` aplica as travas: PAR-Q+ positivo desliga o treino automático, dor relatada reduz a carga ou troca o exercício.
- `calibration.js`, `metrics.js` e `shadow.js` calibram as sugestões e as registram em modo "sombra" para auditoria antes de aparecerem para o usuário.

Cada sugestão guarda a versão das regras que a produziu (`rules-N`). As funções novas entram atrás de *feature flags* controladas pelo servidor.

## Stack

- HTML, CSS e JavaScript puros (ES modules), sem framework e sem etapa de build
- PWA com Service Worker (`sw.js`) e `manifest.json`: instala no celular e funciona offline
- Estado local em `localStorage`, com fila de sincronização (`neon-sync.js`)
- API serverless em `api/` (Vercel Functions): autenticação, conta, sincronização e relatório de erros
- Postgres no **Neon**, com Row Level Security (migrações em `db/migrations/`)
- `jose` para JWT e `playwright-core` para os testes de ponta a ponta

---

> 🔒 **O código-fonte deste projeto é privado.** Este repositório é uma vitrine pública com a descrição e as telas do produto.
>
> Feito por **[Mateus Westin](https://github.com/MateusWestin)** · [Maw Tech](https://www.mawtech.com.br) · [mateuswestin.com](https://mateuswestin.com/)
