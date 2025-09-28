* `OfflineWallet.java`: Die Kernklasse, die eine Wallet repräsentiert. Sie verwaltet die Anmeldeinformationen (Credentials) und kann Transaktionen signieren.

* `OfflineTXCreator.java`: Verantwortlich für die Erstellung, Verwaltung und das Senden von Transaktionen. Diese Klasse verwaltet die Nonce, erstellt signierte Transaktionen und kann diese als Stapel senden.

* `WalletController.java`: Die Controller-Klasse für die JavaFX-Benutzeroberfläche. Sie verbindet die UI-Elemente mit der Logik der OfflineWallet und des OfflineTXCreator.