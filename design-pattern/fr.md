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
// Axe 1 : Implémentation (le canal technique)
interface Sender {
    void send(String text);
}
class EmailSender implements Sender { public void send(String t) { /* ... */ } }
class SmsSender implements Sender   { public void send(String t) { /* ... */ } }

// Axe 2 : Abstraction (le métier) qui contient le "pont" (sender)
abstract class Message {
    protected final Sender sender;

    protected Message(Sender sender) { this.sender = sender; }
    abstract void notifyUser(String content);
}

class Alert extends Message {
    Alert(Sender sender) { super(sender); }

    @Override
    void notifyUser(String content) { sender.send("URGENT: " + content); }
}

// Utilisation : on combine librement les deux axes
Message urgentSms = new Alert(new SmsSender());
```


