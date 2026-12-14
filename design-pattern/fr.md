# Adapter VS Bridge

Adapter est à utiliser lorsqu'on ne se rend compte qu'après coup qu'on doit faire communiquer deux interfaces ensemble. Il permet de faire fonctionner des interfaces qui n'étaient pas compatibles à la base.

Bridge s'utilise quand on sait d'avance qu'il va falloir plusieurs implémentations pour une interface. Cela permet de découpler une abstraction de ses implémentations.

## Exemples (généré par IA)

### Adapter

``` java
// Ce que notre code attend
interface Logger {
    void log(String msg);
}

// Classe tierce existante mais incompatible
class OldPrinter {
    void printText(String text) { System.out.println(text); }
}

// L'Adapter fait le lien après coup
class PrinterAdapter implements Logger {
    private final OldPrinter printer;

    PrinterAdapter(OldPrinter printer) { this.printer = printer; }

    @Override
    public void log(String msg) { printer.printText(msg); }
}
```

Ce que ça permet: utiliser notre `OldPrinter` avec notre `Logger`.

### Bridge

```java
// --- AXE 1 : L'Implémentation (le canal technique) ---
interface Sender {
    void send(String text);
}

class EmailSender implements Sender {
    public void send(String t) { System.out.println("[Email] " + t); }
}

class SmsSender implements Sender {
    public void send(String t) { System.out.println("[SMS] " + t); }
}

// --- AXE 2 : L'Abstraction (la logique métier) ---
abstract class Message {
    protected final Sender sender; // Le "pont"

    protected Message(Sender sender) { this.sender = sender; }
    abstract void notifyUser(String content);
}

// 1ère spécialisation métier : l'alerte urgente
class Alert extends Message {
    Alert(Sender sender) { super(sender); }

    @Override
    void notifyUser(String content) {
        sender.send("URGENT : " + content.toUpperCase());
    }
}

// 2ème spécialisation métier : le rapport quotidien
class Report extends Message {
    Report(Sender sender) { super(sender); }

    @Override
    void notifyUser(String content) {
        String formatted = "--- Rapport du jour ---\n" + content;
        sender.send(formatted);
    }
}

// --- UTILISATION ---
public class Main {
    public static void main(String[] args) {
        // On combine librement n'importe quel Message avec n'importe quel Sender
        Message urgentSms = new Alert(new SmsSender());
        Message dailyReportEmail = new Report(new EmailSender());

        urgentSms.notifyUser("Serveur hors ligne");
        dailyReportEmail.notifyUser("142 ventes aujourd'hui");
    }
}
```

Ce que ça permet: découpler notre `Sender` du type de `Message` envoyé.
