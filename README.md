# Drift Legends 2 – Community Anti-Cheat Patch (Client-side Filter)

## Overview

This patch applies a lightweight client-side sanity filter to reduce obvious leaderboard abuse (idle drift, macro farming, unrealistic runs).
It does **not** replace server-side validation, but significantly improves fairness for normal players.

---

# 🇧🇷 PT-BR

## O que isso faz

* Bloqueia drift parado
* Exige movimento real do carro
* Reduz farm por macro
* Mantém gameplay normal intacto

## Como instalar (Steam)

1. Vá até a pasta do jogo:

```
Steam\steamapps\common\Drift Legends 2\Drift Legends 2_Data\Managed\
```

2. Faça backup do arquivo:

```
Assembly-CSharp.dll
```

3. Substitua pelo arquivo modificado.

4. Inicie o jogo.

---

## O que foi alterado

Arquivo:

```
Assembly-CSharp.dll
```

Classe:

```
RCC_CarControllerV3
```

Método:

```
DriftVariables()
```

### Alterações aplicadas

Antes:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0)
```

Depois:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0 && this.speed > 10f)
```

---

Antes:

```csharp
if (this.speed > 10f)
```

Depois:

```csharp
if (this.speed > 10f && this.rigid.velocity.magnitude > 5f)
```

---

## Resultado

* Evita pontuação sem movimento real
* Reduz exploits simples
* Não impacta jogadores legítimos

---

## Importante

* Isso é apenas uma mitigação client-side
* Anti-cheat real deve ser feito no servidor

---

# 🇺🇸 ENGLISH

## What this does

* Blocks idle drifting
* Requires actual vehicle movement
* Reduces macro farming
* Keeps normal gameplay unchanged

## Installation (Steam)

1. Navigate to:

```
Steam\steamapps\common\Drift Legends 2\Drift Legends 2_Data\Managed\
```

2. Backup:

```
Assembly-CSharp.dll
```

3. Replace with patched version

4. Launch the game

---

## Changes

File:

```
Assembly-CSharp.dll
```

Class:

```
RCC_CarControllerV3
```

Method:

```
DriftVariables()
```

### Patch

Before:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0)
```

After:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0 && this.speed > 10f)
```

---

Before:

```csharp
if (this.speed > 10f)
```

After:

```csharp
if (this.speed > 10f && this.rigid.velocity.magnitude > 5f)
```

---

## Result

* Prevents scoring without movement
* Reduces basic cheating
* No impact on legit players

---

## Note

* This is client-side mitigation only
* Proper anti-cheat must be server-side

---

# 🇩🇪 DEUTSCH

## Was das bewirkt

* Verhindert Drift im Stand
* Erfordert echte Bewegung
* Reduziert Macro-Farming
* Normales Gameplay bleibt unverändert

## Installation

1. Gehe zu:

```
Steam\steamapps\common\Drift Legends 2\Drift Legends 2_Data\Managed\
```

2. Backup erstellen:

```
Assembly-CSharp.dll
```

3. Ersetzen

4. Spiel starten

---

## Änderungen

Klasse:

```
RCC_CarControllerV3
```

Methode:

```
DriftVariables()
```

### Patch

Vorher:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0)
```

Nachher:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0 && this.speed > 10f)
```

---

Vorher:

```csharp
if (this.speed > 10f)
```

Nachher:

```csharp
if (this.speed > 10f && this.rigid.velocity.magnitude > 5f)
```

---

## Ergebnis

* Kein Score ohne Bewegung
* Weniger einfache Cheats
* Keine Nachteile für ehrliche Spieler

---

# 🇷🇺 РУССКИЙ

## Что делает патч

* Блокирует дрифт на месте
* Требует реального движения
* Снижает использование макросов
* Не влияет на обычных игроков

## Установка

1. Перейти:

```
Steam\steamapps\common\Drift Legends 2\Drift Legends 2_Data\Managed\
```

2. Сделать резервную копию:

```
Assembly-CSharp.dll
```

3. Заменить файл

4. Запустить игру

---

## Изменения

Класс:

```
RCC_CarControllerV3
```

Метод:

```
DriftVariables()
```

### Патч

До:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0)
```

После:

```csharp
if (Mathf.Abs(wheelHit.sidewaysSlip) > 0.25f && this.direction >= 0 && this.speed > 10f)
```

---

До:

```csharp
if (this.speed > 10f)
```

После:

```csharp
if (this.speed > 10f && this.rigid.velocity.magnitude > 5f)
```

---

## Результат

* Нет очков без движения
* Снижение простых читов
* Без влияния на честных игроков

---

## Итог

* Клиентская защита (не полная)
* Требуется серверная проверка
