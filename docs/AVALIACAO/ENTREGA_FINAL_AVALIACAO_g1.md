# Avaliação Final - Grupo G1

**Projeto:** ResolveAí, app mobile (Expo / React Native, TypeScript, Expo Router) para gestão de demandas urbanas da Smart City. O cliente consome uma API Flask externa (Render), que não está neste repositório. O app cobre cadastro/login com perfis Cidadão e Gestor Público, CRUD de demandas com foto (câmera) e GPS, filtros no backend, notificações de mudança de status, painel de métricas e tela de insights para o gestor, cache offline com AsyncStorage e atualizações OTA com expo-updates. O estado global usa Context (sessão) e Zustand (demandas).

## Membros

- VICTOR CÉSAR MATIAS DA SILVA
- PETERSON JESUS FEITOSA DE MELO
- DEYVISON MUNIZ CONRADO
- MARIA APARECIDA EVELLIN RODRIGUES DA SILVA
- ANDRÉ FELIPE DA SILVA BRAGA
- MANUELE MACEDO PEREIRA DA SILVA
- JENIFFER CRISTINE LOPES DA CONCEICAO
- LETICIA GABRIELLA DA COSTA SILVA
- LEVI MORAES MOURA ANDRADE
- RHALDNEY ROBERT CHAVES DINIZ
- LUIZ HENRIQUE SOUZA DA CONCEIÇÃO

## Tabela de Avaliação (Total: 4,0 pontos)

| Item | Acompanhamento | Máx | Nota | Evidência / Observações |
| :--- | :--- | :---: | :---: | :--- |
| 1. Estado global (Context ou Zustand) | 06/11 | 0,25 | 0,25 | `src/auth/AuthContext.tsx` (Context: sessão, usuário, login/register/logout) e `src/stores/demandStore.ts` (Zustand: lista, filtros, paginação, `byId`). Os dois stores são usados em telas e hooks. |
| 2. Signup, login/logout e perfis | 06/11 | 0,25 | 0,25 | `src/api/auth.ts` (`POST /auth/register`, `POST /auth/login`, `GET /auth/logout`); `AuthContext.register` loga após o cadastro. Perfil por `role`: `src/domain/demanda.ts` (`isGestor`); `app/(app)/(tabs)/index.tsx` mostra `PainelGestorScreen` para gestor e `HomeScreen` para cidadão. Backend externo (ver "Itens não verificados"). |
| 3. Sessão persistida, JWT nas requisições, rotas protegidas | 06/11 | 0,25 | 0,25 | Tokens em SecureStore (`src/auth/storage.ts`, chave `resolveai.auth.tokens`). Bearer injetado por interceptor em `src/api/client.ts`. Refresh com fila única (`refreshInFlight`). Rotas protegidas por `Stack.Protected` em `app/_layout.tsx`. Bootstrap com `GET /auth/me` em `AuthContext.tsx`. `app/(app)/insights.tsx` redireciona cidadão. |
| 4. CRUD de demandas integrado à API real | 06/11 | 0,25 | 0,25 | `src/api/demandas.ts`: `listarDemandas`, `obterDemanda`, `criarDemanda`, `atualizarDemanda`, `atualizarStatusDemanda`, `excluirDemanda`, `enviarFotoDemanda`. Não há dado mockado no código. A persistência em banco está no backend externo, não verificável aqui. |
| 5. Notificações (Expo Notifications) ligadas ao fluxo | 13/11 | 0,25 | 0,25 | `src/notifications/notifications.ts` (permissão, canal "demandas", `getExpoPushTokenAsync`, `PUT /auth/push-token`, aviso local de fallback). `src/notifications/useDemandNotifications.ts` (listener de recebimento, toque abre o detalhe). `src/stores/demandStore.ts` dispara o aviso quando o status muda. O envio do push pelo backend não é verificável aqui. |
| 6. Integração com Segurança e Dados (painel do gestor) | 13/11 | 0,25 | 0,25 | `src/api/metricas.ts` (total, por status, por categoria, tempo médio). `src/screens/gestor/PainelGestorScreen.tsx` exibe os indicadores. Controle de acesso por perfil em `app/(app)/insights.tsx` e `src/domain/demanda.ts`. A camada "SEG" não aparece como módulo separado no código. |
| 7. Filtros por categoria, região e status na API | 13/11 | 0,25 | 0,25 | `src/stores/demandStore.ts` (`toApiParams` envia `status`, `categoria`, `regiao`, `q` para `GET /api/demandas`). `src/screens/demandas/DemandasListaScreen.tsx` (SegmentedControl de status, SelectField de categoria e região, SearchBar). Filtragem local só offline (`applyFiltersLocally`). |
| 8. Configuração do EAS e primeiro build (APK/IPA) | 13/11 | 0,25 | 0,25 | `eas.json` (perfis `preview` com `buildType: apk` e `production`, `EXPO_PUBLIC_API_URL` apontando para o Render). `app.json` (`extra.eas.projectId`, bundle `br.com.resolveai.app`). `APKs/G1-smart-city.apk` existe (124 MB). |
| 9. Atualizações OTA (expo-updates) | 20/11 | 0,25 | 0,25 | `src/updates/useOtaUpdates.ts` (verifica, baixa e pergunta antes de reiniciar, desligado em `__DEV__`). `app.json` com `updates.url` e `runtimeVersion: appVersion`. `eas.json` com canais. Confirmado no APK: a biblioteca e a função `checkAndFetchUpdate` aparecem no bundle. Publicação de um update real não é verificável. |
| 10. Modo offline / cache local (AsyncStorage) | 20/11 | 0,25 | 0,25 | `src/storage/cache.ts` (prefixo `resolveai.cache.`; `sessionUser`, `demandas.lista`, `demandas.porId`). Restauração de sessão offline em `AuthContext.tsx`. Fallback de lista e detalhe em `demandStore.ts`. Aviso `OfflineBanner`. Testes em `src/stores/demandStore.offline.test.ts` e `src/storage/cache.test.ts`. |
| 11. Loading, validação de formulários e erros de comunicação | 20/11 | 0,25 | 0,25 | Validação com zod + react-hook-form (`src/screens/demandas/demandaForm.schema.ts`, `src/screens/auth/*.schema.ts`). Erros 400 mapeados por campo (`ApiValidationError` em `src/api/envelope.ts`). `NetworkError` com mensagem de conexão. Timeout de 15 s (`src/api/client.ts`). Estados `loading`/`error`/`ready` em `DemandasListaScreen.tsx`. Loading em `src/screens/LoadingScreen.tsx`. |
| 12. Organização arquitetural (rotas, componentes, serviços, stores, tipos) | 20/11 | 0,25 | 0,25 | Separação clara: `app/` (rotas), `src/api/` (serviços), `src/stores/`, `src/auth/`, `src/components/`, `src/domain/`, `src/types/index.ts` (reexporta os tipos definidos em `src/api/*`, sem duplicar). Há 49 arquivos de teste. Pequena inconsistência de documentação em `docs/demandas.md` (ver melhorias). |
| 13. Refinamento de UX/UI (GlueStack e/ou NativeWind) | 27/11 | 0,25 | 0,25 | NativeWind v4 em `package.json`, `tailwind.config.js` e `src/theme/tokens.json`. Classes `className` em 12 arquivos (ex.: `src/screens/home/PlaceholderScreen.tsx`). Commit `c4e4911` "Refine the UI with NativeWind". GlueStack não usado. Adoção parcial: 22 arquivos ainda usam `StyleSheet.create`. |
| 14. Fluxo end-to-end | 27/11 | 0,25 | 0,25 | Código cobre o fluxo: `src/screens/auth/LoginScreen.tsx` → `app/(app)/nova-demanda.tsx` (`NovaDemandaScreen.tsx`: câmera `CameraCapture`, galeria, GPS via `src/hooks/useCurrentAddress.ts`, `criarDemanda` + `enviarFotoDemanda`) → `DemandasListaScreen.tsx` (filtros) → `DemandaDetalheScreen.tsx` (gestor altera status via `changeStatus`) → notificação. A execução e o screencast não foram verificados (ver "Itens não verificados"). |
| 15. Build final empacotado (APK/IPA) executável | 27/11 | 0,25 | 0,125 | `APKs/G1-smart-city.apk` (nome correto). Parcial: o `commitTime` do bundle (`assets/app.config` / `app.manifest`) é 23/11/2026, anterior às mudanças de 27/11. A string "Insights da cidade" não aparece no bundle, então esse build não contém a tela final. O manifesto pede `RECORD_AUDIO`, apesar de `recordAudioAndroid: false` em `app.json`. Não foi possível instalar o APK. |
| 16. Repositório documentado (README, endpoints, vídeo) | 27/11 | 0,25 | 0,25 | `README.md`: execução, variáveis (`EXPO_PUBLIC_API_URL`, `.env.example`), build EAS, endpoints (tabelas em §6), links para Swagger (`smart-city-z13w.onrender.com/docs/`), Postman e screencast (Google Drive). Documentação extra em `docs/auth-flow.md`, `docs/demandas.md`, `docs/offline-e-ota.md`. Banco de dados descrito apenas por referência ao repositório do backend. |
| **TOTAL** | | **4,00** | **3,875** | |

## Pontos Positivos

- **Sessão e segurança bem tratadas:** tokens no SecureStore (`src/auth/storage.ts`), refresh com fila única para evitar logout indevido com 401 concorrentes (`src/api/client.ts`) e limpeza do cache ao trocar de conta (`src/auth/AuthContext.tsx`, `clearSessionData`).
- **Store e cache bem pensados:** `src/stores/demandStore.ts` descarta respostas antigas (`requestSeq`), detecta mudança de status vinda da API e cai para o cache quando não há rede.
- **Erros de API tratados de forma consistente:** `src/api/envelope.ts` separa erro de validação por campo, erro de rede e mensagem genérica, e os formulários usam esse mapeamento (`NovaDemandaScreen.tsx`).
- **Testes abrangentes para a complexidade do projeto:** 49 arquivos de teste, incluindo offline (`src/stores/demandStore.offline.test.ts`), refresh e notificações (`src/notifications/notifications.test.ts`), e rotas com o Expo Router (`src/navigation/routing.test.tsx`).
- **Documentação honesta sobre limitações:** o README explica que o push remoto não funciona no Expo Go Android e descreve o fallback local.

## Pontos de Melhoria / Pendências

- **APK desatualizado em relação à entrega final:** `APKs/G1-smart-city.apk` foi gerado com o bundle de 23/11, sem a tela de Insights (27/11). Gerar e entregar o APK a partir do commit final (`dfa4910`).
- **Permissão de áudio indevida:** o APK declara `android.permission.RECORD_AUDIO`, embora `app.json` (plugin `expo-camera`) defina `recordAudioAndroid: false`. Verificar a configuração do build e remover a permissão.
- **Regra de exclusão divergente da documentação:** o README (§8) diz que o gestor "não pode excluir demandas já concluídas". Em `src/domain/demanda.ts` (`podeExcluir`, linha 105-106), o gestor pode excluir qualquer demanda. A regra precisa ser alinhada entre README, código e backend.
- **Documentação desatualizada:** `docs/demandas.md` diz que `perfil.tsx` é placeholder, mas `app/(app)/(tabs)/perfil.tsx` renderiza `PerfilScreen`.
- **Estilização mista:** NativeWind em 12 arquivos e StyleSheet em 22. Padronizar ou documentar o critério.
- **Aba Mapa é placeholder** (`app/(app)/(tabs)/mapa.tsx`, `PlaceholderScreen`). Não é requisito explícito do acompanhamento, mas aparece na navegação.
- **Backend fora do repositório:** a API Flask e o banco não estão aqui. Recomenda-se incluir ao menos o link e a versão do backend usada na entrega, e o arquivo `swagger.yaml` ou a coleção Postman exportada.
- **Arquivo de ambiente versionado:** `.env.production` está no git (`git ls-files`). A URL não é segredo, mas o padrão é manter ambientes fora do versionamento, salvo decisão explícita.
- **Autoria não rastreável:** o histórico tem um único autor. Se a entrega foi dividida entre integrantes, os commits não mostram a divisão.

## Itens não verificados

- **Publicação OTA (item 9):** não foi verificado se um update foi publicado no canal `preview` ou `production`.
- **Testes:** a suíte (49 arquivos) não foi executada, pois a avaliação é somente leitura. Não foi feito `tsc --noEmit`.
