# Transformieren des Encodings einer csv-Datei von cp1252 to utf8 mit n8n

Dieser Workflow dient als Anleitung, um eine auf einem Windows-Rechner in cp1252-Encoding gespeicherte csv-Datei in utf8-Encoding zu transformieren und sie anschließend auf einen Linux-Fedora Container per SSH zu kopieren.

Bevor es los geht: Auf dem Windows-Rechner muss ein Verzeichnis C:/n8n_files existieren oder angelegt werden. Falls ein anderes Verzeichnis zum Ablegen der csv-Dateien genutzt werden soll, muss Zeile 41 in der compose.yaml angepasst werden. ( <mark>- <your-directory-here>:/files</mark> )

## Docker-Setup

### 1. Git clone repository:
```shell
git clone https://github.com/jan-lindner00/encoding-transformation-n8n.git
```

### 1. SSH_Schlüssel erzeugen in Powershell:
```shell
ssh-keygen -t ed25519 -f fedora/n8n_key -C "n8n"
```

empty passphrase

#### Privaten Schlüssel in die Zwischenablage kopieren (falls benötigt):
```shell
Get-Content fedora/n8n_key -Raw | Set-Clipboard
```

### 2. Container bauen und starten:
```shell
docker compose up -d --build 
```
oder <mark>compose_up.bat</mark> ausführen


### 3. einmalig Rechte setzen (dafür muss der Container laufen):
```shell
docker compose exec fedora chown -R n8n:n8n /files
```

### 4. testen:
```shell
docker compose exec fedora ls -la /files
```

## n8n-Workflow erstellen

### 1. n8n Service über Browser aufrufen:
<mark>[http://localhost:5678/](http://localhost:5678/ "n8n im Browser öffnen")</mark>

### 2. Anmelden oder Konto erstellen:
keine Erläterung

### 3. Worflow erstellen und bennenen:
keine Erläuterung

## n8n-Workflow

![Overview des Workflows](./assets/overview.png)

### 1. Node (Local File Trigger):
- Auslöser des Workflows
- Unter Triggern <mark>Local File</mark> auswählen
- anschließend <mark>changes involving a specific folder</mark> auswählen
- folder to watch: <mark>/files</mark>
- Aktionen, bei denen der Workflow ausgelöst werden soll, auswählen (z.B. <mark>File added</mark>, <mark>File changed</mark>)
- unter Optionen: <mark>Await Write Finish</mark> und <mark>Use Polling</mark> aktivieren
- optional: <mark>max. folder-depth</mark> festlegen

Bsp.:

![Trigger-Konfiguration](./assets/trigger.png)

### 2. Node (Read/Write File from Disk):
- neue Node erstellen, <mark>Read/Write File from Disk</mark> auswählen
- Operation: <mark>Read File from Disk</mark>
- File(s) Selectors: <mark>/files/*.csv</mark>
- File Extension: <mark>csv</mark>

Bsp.:

![Node: Read Files from Disk](./assets/read-from-disk.png)

### 3. Node (Convert binary files to Base64):
- um das encoding der csv-Datei mit einem Python Skript ändern zu können, müssen die Daten als base64-string vorliegen
- neue Node: <mark>Extract from file > Move file to Base64 string</mark> auswählen
- Input Binary Field: <mark>data</mark>
- Destination Output Field: <mark>data</mark>
- unter Options: <mark>Keep Source > Both</mark> auswählen

Bsp.:

![Node: Extract from File](./assets/extract-from-file.png)

### 4. Node (Codeblock in Python):
- Hier wird das Python-Skript zum ändern des Encodings von Dateiname und Dateicontent eingefügt
- neue Node: <mark>Code > Code in Python</mark> auswählen
- als Mode <mark>Run Once For All Items</mark> auswählen
- unter <mark>Python</mark> folgenden Code einfügen:

```python
import base64
import unicodedata

def to_utf8_name(name):
    try:
        return name.encode("cp1252").decode("utf-8")
    except UnicodeError:
        return name  # war schon in Ordnung

def to_unix_name(name):
    safe = unicodedata.normalize("NFC", name)
    safe = "".join("_" if c in "/\\" or ord(c) < 32 or ord(c) <mark> 127 else c for c in safe)
    if safe in ("", ".", ".."):
        safe = "datei"

    base, dot, ext = safe.rpartition(".")
    if not base:
        base, ext = safe, ""
    else:
        ext = dot + ext
    if len(ext.encode("utf-8")) > 20:
        ext = ""
    while len((base + ext).encode("utf-8")) > 255:
        base = base[:-1]
    return base + ext

result = []
for item in _items:
    raw = base64.b64decode(item["json"]["data"])
    try:
        text = raw.decode("utf-8-sig")
    except UnicodeDecodeError:
        text = raw.decode("cp1252", errors="replace")

    name = item["binary"]["data"].get("fileName", "datei.csv")
    result.append({"json": {
        "data": base64.b64encode(text.encode("utf-8")).decode("ascii"),
        "fileName": to_unix_name(to_utf8_name(name)),
    }})

return result
```

Bsp.:

![Node: Python-Skript](./assets/python-skript.png)

### 5. Node (Convert Base64 string to csv file):
- neue Node: <mark>Convert to file > Move Base64 string to file</mark> auswählen
- Base64 Input Field: <mark>data</mark>
- Put Output File in Field: <mark>data</mark>
- Options:
    - FileName: (Expression) 
    ```js
    {{ $json.fileName }}
    ```
    - MIME Type: <mark>text/csv</mark>

Bsp.:

![Node: Convert Base64 string to csv file](./assets/convert-base64-csv.png)

### 6. Node (Upload File via SSH):
- This node uploads the utf8-encoded csv file via SSH to the Fedora Container and saves it under <mark>/files/<your-folder-name-here></mark>
- neue Node: <mark>SSH > Upload a file</mark> auswählen
- Credential: <mark>SSH Private Key</mark> auswählen und konfigurieren (Bleistiftsymbol):

    - Host: <mark>fedora</mark>
    - Port: <mark>22</mark>
    - Username: <mark>n8n</mark>
    - Private Key: <mark><copy-your-private-key-here></mark> (Private Key in Zwischenablage kopieren; Befehl von oben nutzen)
    - Passphrase: <mark> </mark> (empty)

Bsp.:
    ![SSH Private Key Account](./assets/ssh-private-key-account.png)

- Resource: <mark>File</mark>
- Operation: <mark>Upload</mark>
- Input Binary Field: <mark>data</mark>
- target: <mark>/files/<your-folder-name-here></mark>

Bsp.:

![Node: Upload File](./assets/upload-file-ssh.png)

### Workflow publishen
- damit der Workflow automatisch startet, muss er zuerst veröffentlicht werden
- ansonsten auf "Execute" klicken und testen

## Testen des Workflows

- Eine cp1252-encoded csv-Datei unter C:\n8n_files auf dem Windows-Rechner ablegen oder eine existierende csv-Datei in dem Verzeichnis bearbeiten
- Der Workflow startet nun automatisch
- die Datei mit geändertem Encoding kann nun im Fedora Docker-Container unter <mark>/files/<your-folder-name-here></mark> betrachtet werden

Viel Spaß beim Testen!
