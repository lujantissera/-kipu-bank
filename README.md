# -kipu-bank# KipuBank

Este contrato inteligente simula una bóveda personal donde cada usuario puede depositar y retirar ETH de forma segura, respetando límites definidos en el momento del despliegue.

El objetivo fue aplicar buenas prácticas de desarrollo en Solidity, incluyendo control de errores personalizados, uso de modificadores, patrón *checks-effects-interactions* y protección contra reentrancias.  
Además, el contrato está documentado con comentarios NatSpec para facilitar su lectura y mantenimiento.


- Los usuarios pueden **depositar ETH** en su bóveda personal.
- Los usuarios pueden **retirar ETH**, pero **solo hasta un tope fijo por transacción** (`withdrawCap`), establecido al desplegar el contrato.
- Existe un **límite global de depósitos** (`bankCap`), que impide superar la capacidad total del banco.
- Cada depósito y retiro genera un **evento** (`Deposited` / `Withdrawn`).
- Se registran los **contadores** de operaciones: `depositCount` y `withdrawCount`.
- Incluye validaciones con **errores personalizados**, un **modificador** (`nonZero`) y una función **privada** de control interno.

---

## Despliegue

El contrato se desarrolló en Remix y probó en Sepolia

https://sepolia.etherscan.io/address/0x966afff36436374778115d9bcb576434edca97cf


## Seguridad

- Se siguen los principios del patrón **checks-effects-interactions**.
- La función `withdraw` está protegida por `nonReentrant` (de OpenZeppelin).
- Validaciones implementadas con **errores personalizados** en lugar de strings.
- No se permiten depósitos ni retiros con monto cero.
- El límite global (`bankCap`) evita que se sobrecargue el contrato.

---

##  Estructura del contrato

- **Variables inmutables:** `withdrawCap`, `bankCap`
- **Variables de almacenamiento:** `_balances`, `_totalAssets`, `depositCount`, `withdrawCount`
- **Eventos:** `Deposited`, `Withdrawn`
- **Errores personalizados:** `ZeroAmount`, `ExceedsWithdrawCap`, `InsufficientBalance`, `BankCapExceeded`, `UnknownFunction`
- **Modificador:** `nonZero(uint256 amount)`
- **Funciones principales:**
  - `deposit()` → permite depositar ETH.
  - `withdraw(uint256 amount)` → permite retirar ETH hasta el tope.
  - `balanceOf(address)` / `totalAssets()` / `getConfig()` → vistas externas.
  - `_credit()` y `_enforceBankCap()` → funciones privadas internas.

---

## Dirección del contrato



- Red: **Sepolia**
- Dirección: 0x966afff36436374778115d9bcb576434edca97cf
- Verificación: https://sepolia.etherscan.io/address/0x966afff36436374778115d9bcb576434edca97cf

---
