# Неделя 15 · Solana Demo Day · РК2

**Сайт (devnet):** https://turauly.github.io/solana-week-14/ · RPC-дашборд: https://turauly.github.io/solana-week-14/dashboard.html

Публичная презентация Liquidity Vault: 5–7 минут, главное — **живая демонстрация**.

- **Сценарий выступления, live demo по шагам, подготовка и ответы на вопросы жюри:** [`DEMO.md`](DEMO.md)
- Продукт (код, интерфейс, devnet): весь проект в этом репозитории, подробности — [`PROJECT.md`](PROJECT.md)

## Структура выступления

| Время | Блок | Что сказать / показать |
|---|---|---|
| ~1 мин | Проблема | Концентрированная ликвидность выгодна, но требует постоянно следить за ценой — обычный пользователь этого не делает |
| ~1 мин | Решение | Vault: внёс токен → получил долю; vault сам меняет токены и держит позицию в Raydium. Деньгами владеет PDA — админ не может их забрать |
| 3 мин | Live demo | подключить кошелёк → внести → обмен → открыть позицию → собрать комиссии → закрыть → вывести |
| ~1 мин | Как устроено | схема аккаунтов, транзакция вывода в Explorer (Inner Instructions: Burn + Transfer от PDA) |
| ~30 сек | Что дальше | автовыход из позиции при выводе, авто-ребалансировка, оценка портфеля через оракул |

## Цифры для выступления (devnet)

- Позиция ±5% заработала **+3.07 A и +3.07 B** комиссий за 6 обменов.
- Ребалансировка: цена ушла за диапазон (1.0006 → 1.0665), позиция переставлена, **цена share 1.0136 (+1.36%)**.
- Swap с завышенным минимумом отклонён Raydium (`TooLittleOutputReceived`) — защита от slippage работает.

## Вопросы жюри — коротко

| Вопрос | Ответ |
|---|---|
| Почему share выдаётся меньше, чем внесено? | Vault уже заработал — 1 share стоит > 1 токена; поздний не забирает доход ранних |
| Кто распоряжается средствами? | Только программа (PDA без ключа); админ управляет стратегией, но вывести себе не может |
| Зачем минимум при обмене? | Защита от slippage: получили меньше — обмен откатывается |
| На чём vault зарабатывает? | Комиссии 0.25% с обменов, проходящих через диапазон позиции |

## Неделя 16 — защита

Каждый объясняет свою часть: ответы на «Проверьте себя» по всем неделям — в [`PROJECT.md`](PROJECT.md),
Security Lab — [`security-lab/README.md`](security-lab/README.md), RWA — [`rwa/README.md`](rwa/README.md).

## Как запустить

Сборка — в WSL Ubuntu (Anchor под Windows работает плохо). Инструменты: Rust, Solana CLI 2.1.21, Anchor CLI 0.31.1, Node 22.

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
sh -c "$(curl -sSfL https://release.anza.xyz/v2.1.21/install)"
cargo install --git https://github.com/coral-xyz/anchor --tag v0.31.1 anchor-cli --locked
solana-keygen new -o ~/.config/solana/id.json   # кошелёк живёт в WSL, не в репозитории
solana config set --url devnet
```

```bash
npm install
anchor build
anchor test                                   # тесты на локальном валидаторе
anchor deploy --provider.cluster devnet       # деплой в devnet (нужно ~2.5 devnet SOL)
```

Devnet SOL: https://faucet.solana.com (вход через GitHub поднимает лимит) или `bash scripts/get-devnet-sol.sh`.

> Если `anchor build` ругается на `edition2024`: lock-файл должен быть собран под rustc 1.79
> (platform-tools Solana 2.1): `CARGO_RESOLVER_INCOMPATIBLE_RUST_VERSIONS=fallback cargo generate-lockfile && cargo update -p blake3 --precise 1.5.5`.

Ключи и seed-фразы в репозиторий не попадают (`.gitignore`). Работаем только в localnet / devnet.
