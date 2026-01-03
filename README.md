# DanielsEconomy API Dokumentation

## 📋 Inhaltsverzeichnis

1. [Installation](#installation)
2. [Grundlagen](#grundlagen)
3. [Geldsystem](#geldsystem)
4. [Account Management](#account-management)
5. [Transaktionen](#transaktionen)
6. [Spezielle Gebühren](#spezielle-gebühren)
7. [State Account](#state-account)
8. [Events](#events)
9. [Best Practices](#best-practices)
10. [Beispiele](#beispiele)

---

## Installation

### Schritt 1: DanielsEconomy als Dependency hinzufügen

**In `plugin.yml`:**
```yaml
name: MeinPlugin
version: 1.0
depend:
  - DanielsEconomy
```

### Schritt 2: JAR als Dependency in build.gradle

```gradle
repositories {
    mavenLocal()
    maven { url 'https://hub.spigotmc.org/nexus/content/repositories/snapshots/' }
}

dependencies {
    compileOnly files('libs/DanielsEconomy.jar')
}
```

### Schritt 3: API importieren

```java
import org.danielsEconnomy.api.EconomyAPI;
import org.danielsEconnomy.api.PlayerAccountAPI;
import org.bukkit.entity.Player;
```

---

## Grundlagen

### API-Instanz abrufen

Die API ist ein Singleton und kann überall verwendet werden:

```java
EconomyAPI api = EconomyAPI.getInstance();
```

### Geldtypen

Das System unterscheidet zwischen zwei Geldtypen:

- **Cash (Bargeld)**: Im Inventar mitgeführtes Geld
- **Bank**: Geld auf der Bank (sicher)

```
┌─────────────────────────┐
│  Spieler Vermögen       │
├─────────────────────────┤
│  Cash: 500$             │
│  Bank: 2000$            │
├─────────────────────────┤
│  Total: 2500$           │
└─────────────────────────┘
```

---

## Geldsystem

### Geld abfragen

```java
EconomyAPI api = EconomyAPI.getInstance();
Player player = // Spieler

// Bargeld
double cash = api.getCash(player);          // z.B. 500.0

// Bankgeld
double bank = api.getBank(player);          // z.B. 2000.0

// Gesamtvermögen
double total = api.getBalance(player);      // z.B. 2500.0
```

### Geld setzen (direkt)

```java
// Setze Bargeld auf exakt 1000$
api.setCash(player, 1000);

// Setze Bankgeld auf exakt 5000$
api.setBank(player, 5000);
```

**Achtung:** Negative Werte werden automatisch zu 0 gesetzt.

### Geld hinzufügen

```java
// Addiere 100$ zum Bargeld
api.addCash(player, 100);

// Addiere 500$ zur Bank
api.addBank(player, 500);
```

### Geld entfernen

```java
// Versuche 50$ Bargeld zu entfernen
if (api.removeCash(player, 50)) {
    player.sendMessage("§aGeld erhalten!");
} else {
    player.sendMessage("§cNicht genug Bargeld!");
}

// Versuche 200$ von der Bank zu entfernen
if (api.removeBank(player, 200)) {
    player.sendMessage("§aGeld von Bank abgehoben!");
} else {
    player.sendMessage("§cNicht genug auf der Bank!");
}
```

### Geld prüfen

```java
// Prüfe ob Spieler 100$ hat
if (api.hasCash(player, 100)) {
    api.removeCash(player, 100);
    player.sendMessage("§aGeld bezahlt!");
}

// Prüfe Bank
if (api.hasBank(player, 500)) {
    // Spieler hat mindestens 500$ auf der Bank
}
```

---

## Account Management

### Account abrufen

```java
Optional<PlayerAccountAPI> accountOpt = api.getAccount(player);

if (accountOpt.isPresent()) {
    PlayerAccountAPI account = accountOpt.get();
    
    String name = account.getPlayerName();
    double total = account.getTotal();
    String status = account.getStatus();     // "active" oder "locked"
    String faction = account.getFaction();
    
    System.out.println(account);  // Schöne Ausgabe
}
```

### Account-Status

```java
// Prüfe ob Account aktiv ist
if (api.isAccountActive(player)) {
    player.sendMessage("§aAccount ist aktiv");
} else {
    player.sendMessage("§cAccount ist gesperrt!");
}

// Sperre Account (Spieler kann keine Transaktionen machen)
api.lockAccount(player);
// → Spieler sieht: "⚠️ Dein Konto wurde gesperrt!"

// Entsperre Account
api.unlockAccount(player);
// → Spieler sieht: "✓ Dein Konto wurde aktiviert!"
```

### Account-Informationen

```java
Optional<PlayerAccountAPI> accountOpt = api.getAccount(player);
if (accountOpt.isPresent()) {
    PlayerAccountAPI account = accountOpt.get();
    
    player.sendMessage("§6=== Dein Account ===");
    player.sendMessage("§7Name: §f" + account.getPlayerName());
    player.sendMessage("§7Cash: §a" + account.getCash() + "$");
    player.sendMessage("§7Bank: §1" + account.getBank() + "$");
    player.sendMessage("§7Total: §2" + account.getTotal() + "$");
    player.sendMessage("§7Status: §b" + account.getStatus());
    if (account.getFaction() != null) {
        player.sendMessage("§7Fraktion: §f" + account.getFaction());
    }
}
```

---

## Transaktionen

### Spieler zu Spieler Zahlung

```java
Player sender = // Absender
Player receiver = // Empfänger
double amount = 100;

if (api.transferMoney(sender, receiver, amount, "Bezahlung für Haus")) {
    // Erfolgreich
    // Beiden Spielern wird eine Nachricht gesendet
} else {
    // Nicht erfolgreich (nicht genug Geld)
}
```

**Output:**
```
Absender: ✓ 100.00$ an EmpfängerName gezahlt
Empfänger: ✓ 100.00$ von AbsenderName erhalten
```

### Geld einzahlen

```java
// Zahle 500$ ins Bargeld ein
api.deposit(player, 500, "cash", "Shop-Gewinn");

// Zahle 1000$ ins Bank-Geld ein
api.deposit(player, 1000, "bank", "Lohnzahlung");
```

### Geld abheben

```java
// Versuche 200$ Bargeld abzuheben
if (api.withdraw(player, 200, "cash", "ATM Abhebung")) {
    player.sendMessage("§aGeld abgehoben!");
}

// Versuche 500$ von der Bank abzuheben
if (api.withdraw(player, 500, "bank", "ATM Abhebung")) {
    player.sendMessage("§aGeld abgehoben!");
}
```

---

## Spezielle Gebühren

### Überblick der Gebührenarten

Diese Gebühren werden von anderen Plugins eingezogen und ins State-Account eingezahlt:

| Gebührenart | Methode | Basis | Multiplikator |
|------------|---------|------|--------------|
| **Medizin** | `deductHealthcareFees()` | Payday-Betrag | Config |
| **Polizei** | `deductPoliceFees()` | Payday-Betrag | Config |
| **Bank** | `deductBankFees()` | Payday-Betrag | Config |
| **Abbos** | `deductSubscriptionFees()` | Payday-Betrag | Config |
| **Sozialvers.** | `deductSocialInsurance()` | Payday-Betrag | Config |

### Medizinische Gebühren (Ambulanz-Plugin)

```java
// Wenn Spieler im Ambulanz heilt wird
EconomyAPI api = EconomyAPI.getInstance();
Player patient = // Spieler der geheilt wird

// Multiplikator basierend auf Heilungskosten (1.0 = Standard)
double multiplier = 1.5;  // 50% teurer

double cost = api.deductHealthcareFees(patient, multiplier);

// Beispiel mit Config-Wert von 0.05 (5%):
// cost = 500 (Payday) * 0.05 * 1.5 = 37.50$

patient.sendMessage("§cMedizingebühren: §6" + cost + "$");
```

### Polizeiliche Gebühren (Police-Plugin)

```java
// Wenn Spieler verhaftet wird
EconomyAPI api = EconomyAPI.getInstance();
Player criminal = // Verhafteter Spieler

// Multiplikator basierend auf Vergehen
double multiplier = 2.0;  // Schweres Vergehen

double fine = api.deductPoliceFees(criminal, multiplier);

// Beispiel: 500 * 0.03 * 2.0 = 30$

criminal.sendMessage("§cGeldbuße: §6" + fine + "$");
```

### Bank-Gebühren (Bank-Plugin)

```java
// Wenn Spieler teure Transaktionen macht
EconomyAPI api = EconomyAPI.getInstance();

double transactionCost = 5000;
double multiplier = transactionCost / 500;  // Basierend auf Transaktionsgröße

double fee = api.deductBankFees(player, multiplier);

player.sendMessage("§cBankgebühren: §6" + fee + "$");
```

### Abo-Gebühren (VIP-Plugin)

```java
// Monatliches VIP-Abo
EconomyAPI api = EconomyAPI.getInstance();

// 2x Standard-Kosten für Premium-Abo
double aboFee = api.deductSubscriptionFees(player, 2.0);

player.sendMessage("§6VIP-Abo: §c-" + aboFee + "$");
```

### Sozialversicherung

```java
// Wird automatisch beim Payday eingezogen
// Manuell eintreiben für spezielle Fälle:

EconomyAPI api = EconomyAPI.getInstance();
double socialFee = api.deductSocialInsurance(player, 1.0);

player.sendMessage("§cSozialversicherung: §6" + socialFee + "$");
```

---

## State Account

Das State Account ist das Steuerkonto der Regierung/des Servers.

### Balance abrufen

```java
EconomyAPI api = EconomyAPI.getInstance();

double stateBalance = api.getStateBalance();
System.out.println("Staatskasse: " + stateBalance + "$");
```

### Balance ändern

```java
// Setze State Account auf genau 10000$
api.setStateBalance(10000);

// Addiere 500$ hinzu
api.addToStateAccount(500);

// Versuche 200$ zu entnehmen
if (api.removeFromStateAccount(200)) {
    System.out.println("Erfolgreich entnommen!");
}
```

### Beispiel: Steuer einzahlen

```java
// Wenn Spieler was verkauft
double salePrice = 1000;
double tax = salePrice * 0.10;  // 10% Steuer

api.addToStateAccount(tax);
api.addCash(player, salePrice - tax);

player.sendMessage("§aVerkauf: §6" + (salePrice - tax) + "$ §8(Steuer: §c" + tax + "§8)");
```

---

## Events

### PlayerMoneyReceiveEvent

Wird geworfen wenn ein Spieler Geld erhält:

```java
import org.danielsEconnomy.api.PlayerMoneyReceiveEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class MyListener implements Listener {
    
    @EventHandler
    public void onMoneyReceive(PlayerMoneyReceiveEvent event) {
        Player player = event.getPlayer();
        double amount = event.getAmount();
        String type = event.getType();      // "cash" oder "bank"
        String reason = event.getReason();  // z.B. "Payday"
        
        player.sendMessage("§aGeld erhalten: §6" + amount + "$");
    }
}
```

### PlayerMoneyLoseEvent

Wird geworfen wenn ein Spieler Geld verliert:

```java
import org.danielsEconnomy.api.PlayerMoneyLoseEvent;

@EventHandler
public void onMoneyLose(PlayerMoneyLoseEvent event) {
    Player player = event.getPlayer();
    double amount = event.getAmount();
    String type = event.getType();
    String reason = event.getReason();
    
    if ("healthcare".equals(reason)) {
        player.sendMessage("§cMedizingebühren: §6-" + amount + "$");
    }
}
```

---

## Best Practices

### 1. Immer Validieren

```java
EconomyAPI api = EconomyAPI.getInstance();

// ❌ FALSCH
api.removeCash(player, 1000);

// ✅ RICHTIG
if (api.hasCash(player, 1000)) {
    if (api.removeCash(player, 1000)) {
        player.sendMessage("§aZahlung akzeptiert!");
    }
} else {
    player.sendMessage("§cNicht genug Geld!");
}
```

### 2. Optional nutzen

```java
EconomyAPI api = EconomyAPI.getInstance();

// ❌ FALSCH
PlayerAccountAPI account = api.getAccount(player).get();  // Kann NPE werfen!

// ✅ RICHTIG
api.getAccount(player).ifPresent(account -> {
    player.sendMessage("Dein Vermögen: " + account.getTotal() + "$");
});

// oder
Optional<PlayerAccountAPI> accountOpt = api.getAccount(player);
if (accountOpt.isPresent()) {
    PlayerAccountAPI account = accountOpt.get();
    // ...
}
```

### 3. Aussagekräftige Nachrichten

```java
// ❌ FALSCH
player.sendMessage("OK");

// ✅ RICHTIG
if (api.transferMoney(from, to, 500, "Hausmietezahlung")) {
    from.sendMessage("§6Hausmietezahlung §7[500$] §aan " + to.getName() + " §aüberwiesen");
} else {
    from.sendMessage("§cTransaktion fehlgeschlagen: Nicht genug Geld");
}
```

### 4. Async-Operationen

```java
// ❌ FALSCH - Im Hauptthread
for (Player player : Bukkit.getOnlinePlayers()) {
    EconomyAPI.getInstance().removeCash(player, 100);
}

// ✅ RICHTIG - Async
Bukkit.getScheduler().runTaskAsynchronously(plugin, () -> {
    for (Player player : Bukkit.getOnlinePlayers()) {
        EconomyAPI.getInstance().removeCash(player, 100);
    }
});
```

### 5. Try-Catch für Fehler

```java
try {
    EconomyAPI api = EconomyAPI.getInstance();
    if (api.transferMoney(sender, receiver, amount, "Trade")) {
        sender.sendMessage("§aHandel erfolgreich!");
    }
} catch (Exception e) {
    plugin.getLogger().severe("Fehler in Economy: " + e.getMessage());
    e.printStackTrace();
}
```

---

## Beispiele

### Beispiel 1: Shop-System

```java
public class ShopListener implements Listener {
    private final EconomyAPI api = EconomyAPI.getInstance();
    
    @EventHandler
    public void onShopPurchase(ShopPurchaseEvent event) {
        Player player = event.getPlayer();
        double price = event.getPrice();
        String itemName = event.getItemName();
        
        // Prüfe Geld
        if (!api.hasCash(player, price)) {
            player.sendMessage("§cNicht genug Geld! Benötigt: §6" + price + "$");
            event.setCancelled(true);
            return;
        }
        
        // Berechne Gebühren
        double fee = price * 0.05;  // 5% Shop-Gebühren
        double playerCost = price + fee;
        
        // Zahle
        if (api.removeCash(player, playerCost)) {
            api.addToStateAccount(fee);
            
            // Item geben
            event.setCancelled(false);
            
            player.sendMessage("§aKauf erfolgreich!");
            player.sendMessage("§7Artikel: §f" + itemName);
            player.sendMessage("§7Preis: §c-" + price + "$ §7(§cGebühren: -" + fee + "$§7)");
        }
    }
}
```

### Beispiel 2: Fraktion-Kasse

```java
public class FactionBank {
    private final EconomyAPI api = EconomyAPI.getInstance();
    
    public void depositToFaction(Player player, double amount, String factionName) {
        if (!api.hasCash(player, amount)) {
            player.sendMessage("§cNicht genug Geld!");
            return;
        }
        
        // Geld abnehmen
        api.removeCash(player, amount);
        
        // Zu State Account (Fraktion-Konten könnten später implementiert werden)
        api.addToStateAccount(amount);
        
        player.sendMessage("§aEingezahlt in §f" + factionName + "§a: §6" + amount + "$");
    }
    
    public void withdrawFromFaction(Player player, double amount, String factionName) {
        double available = api.getStateBalance();
        
        if (available < amount) {
            player.sendMessage("§cNicht genug Geld in der Kasse!");
            return;
        }
        
        // Von State Account abnehmen
        if (api.removeFromStateAccount(amount)) {
            // Zu Spieler geben
            api.addCash(player, amount);
            
            player.sendMessage("§aAusgezahlt von §f" + factionName + "§a: §6" + amount + "$");
        }
    }
}
```

### Beispiel 3: Job-System

```java
public class JobManager {
    private final EconomyAPI api = EconomyAPI.getInstance();
    
    public void payForJob(Player player, String jobName, double baseWage) {
        // Berechne Bonusse/Multiplikatoren
        double multiplier = 1.0;
        
        if (player.hasPermission("job.vip")) {
            multiplier = 1.5;  // 50% mehr
        }
        
        double totalWage = baseWage * multiplier;
        
        // Zahle Spieler
        api.addCash(player, totalWage);
        
        // Log
        api.getDatabaseManager().logTransaction(
            "job_system",
            player.getUniqueId().toString(),
            totalWage,
            "job_payment",
            "cash",
            "Job: " + jobName
        );
        
        player.sendMessage("§aJob abgeschlossen: §f" + jobName);
        player.sendMessage("§7Lohn: §6+" + totalWage + "$");
    }
}
```

### Beispiel 4: Geldstrafe (Police-Plugin)

```java
public class PoliceFineSystem {
    private final EconomyAPI api = EconomyAPI.getInstance();
    
    public void finePlayer(Player criminal, Player officer, String reason, double baseFine) {
        // Berechne Geldstrafe
        double fine = api.deductPoliceFees(criminal, baseFine / 500);
        
        // Hälfte an Officer
        double officerShare = fine * 0.5;
        api.addCash(officer, officerShare);
        
        // Rest ins State Account
        api.addToStateAccount(fine - officerShare);
        
        // Nachrichten
        criminal.sendMessage("§c⚖️ GELDSTRAFE");
        criminal.sendMessage("§7Grund: §f" + reason);
        criminal.sendMessage("§7Betrag: §c-" + fine + "$");
        
        officer.sendMessage("§aGeldstrafe eingezogen!");
        officer.sendMessage("§7Ihre Gebühr: §6+" + officerShare + "$");
    }
}
```

---

## Fehlerbehandlung

### Häufige Fehler

```java
// ❌ FEHLER 1: API nicht verfügbar
EconomyAPI api = null;
try {
    api = EconomyAPI.getInstance();
    api.removeCash(player, 100);
} catch (Exception e) {
    // DanielsEconomy nicht installiert!
}

// ✅ LÖSUNG: Dependency in plugin.yml

// ❌ FEHLER 2: Spieler ist null
Player player = Bukkit.getPlayer(playerName);
api.addCash(player, 100);  // NPE wenn Spieler offline!

// ✅ LÖSUNG: Prüfen
if (player != null && player.isOnline()) {
    api.addCash(player, 100);
}

// ❌ FEHLER 3: Negative Beträge
api.removeCash(player, -100);  // Addiert stattdessen!

// ✅ LÖSUNG: Validieren
if (amount > 0) {
    api.removeCash(player, amount);
}
```

---

## Support & Weitere Infos

- **Plugin-Ordner**: `plugins/DanielsEconnomy/`
- **Datenbank**: `plugins/DanielsEconomy/economy.db` (SQLite)
- **Config**: `plugins/DanielsEconomy/config.yml`

Bei Fragen oder Problemen: Schau in die DanielsEconomy plugin.yml!

---

**Version:** 1.0  
**Letztes Update:** 2026-01-03  
**Kompatibilität:** Spigot/Paper 1.16+
