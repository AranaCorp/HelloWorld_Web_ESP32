# HelloWorld Web ESP32

## Overview

The traditional Hello World verifies that a compiler or interpreter is working correctly.

For embedded web development, a more useful first step is to verify that:

- the ESP32 can connect to WiFi
- SPIFFS is working
- a web server can serve files
- JavaScript can communicate with the ESP32

This tutorial implements a minimal web application running directly on an ESP32.

---

## Features

- WiFi connection
- SPIFFS filesystem
- Embedded HTTP server
- HTML/CSS/JavaScript webpage
- AJAX-style updates using JavaScript Fetch API
- Dynamic data exchange without page refresh

---

## System Architecture

<table>
    <tbody>
        <tr>
            <th>INPUTS </th>
            <th>MEMORY</th>
            <td>SPIFFS</td>
            <th>OUTPUTS</th>
        </tr>
        <tr>
            <td rowspan=3>
                Browser Request
            </td>
            <th colspan=2 rowspan=2>ESP32</th>
            <td rowspan=3>
                Web Page
            </td>
        </tr>
        <tr>
        </tr>
        <tr>
            <td colspan=2 rowspan=4>
                Arduino Framework<br>
                WiFi Library<br>
                WebServer
            </td>
        </tr>
        <tr>
            <th>RTC</th>
            <th>INTERFACES</th>
        </tr>
        <tr>
            <td rowspan=2>
                millis()
            </td>
            <td rowspan=2>
                WiFi
            </td>
        </tr>
        <tr>
        </tr>
    </tbody>
</table>

---

## Folder Structure

```text
HelloWorld_Web_ESP32/
│
├── README.md
├── src/
│   └── HelloWorld_Web_ESP32.ino
├── data/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── resources/
```

---

## Prerequisites

- Arduino IDE
- ESP32 Board Package
- ESP32 connected through USB

Libraries:

- WiFi
- SPIFFS
- ESPAsyncWebServer
- AsyncTCP

---

## Build and Upload

### Upload SPIFFS Files

Upload files located in:

```text
data/
```

to SPIFFS using:

Tools → ESP32 Sketch Data Upload

### Upload Firmware

Compile and upload:

```text
src/HelloWorld_Web_ESP32.ino
```

---

## Usage

1. Power the ESP32
2. Open Serial Monitor
3. Note the assigned IP address

Example:

```text
192.168.1.50
```

4. Open a browser

```text
http://192.168.1.50
```

You should see:

```text
Hello World from ESP32
```

The uptime value updates dynamically using JavaScript without refreshing the page.

---

## Concepts Covered

### Embedded Web Server

Serve static files from SPIFFS.

### HTML/CSS

Build a user interface.

### JavaScript

Update data dynamically.

### AJAX

Request data from the ESP32 without reloading the page.

### REST Endpoint

ESP32 exposes:

```text
/api/status
```
# HelloWorld Web ESP32

## Overview

The traditional Hello World verifies that a compiler or interpreter is working correctly.

For embedded web development, a more useful first step is to verify that:

- the ESP32 can connect to WiFi
- SPIFFS is working
- a web server can serve files
- JavaScript can communicate with the ESP32

This tutorial implements a minimal web application running directly on an ESP32.

---

## Features

- WiFi connection
- SPIFFS filesystem
- Embedded HTTP server
- HTML/CSS/JavaScript webpage
- AJAX-style updates using JavaScript Fetch API
- Dynamic data exchange without page refresh

---

## System Architecture

<table>
    <tbody>
        <tr>
            <th>INPUTS </th>
            <th>MEMORY</th>
            <td>SPIFFS</td>
            <th>OUTPUTS</th>
        </tr>
        <tr>
            <td rowspan=3>
                Browser Request
            </td>
            <th colspan=2 rowspan=2>ESP32</th>
            <td rowspan=3>
                Web Page
            </td>
        </tr>
        <tr>
        </tr>
        <tr>
            <td colspan=2 rowspan=4>
                Arduino Framework<br>
                WiFi Library<br>
                WebServer
            </td>
        </tr>
        <tr>
            <th>RTC</th>
            <th>INTERFACES</th>
        </tr>
        <tr>
            <td rowspan=2>
                millis()
            </td>
            <td rowspan=2>
                WiFi
            </td>
        </tr>
        <tr>
        </tr>
    </tbody>
</table>

---

## Folder Structure

```text
HelloWorld_Web_ESP32/
│
├── README.md
├── src/
│   └── HelloWorld_Web_ESP32.ino
├── data/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── resources/
```

---

## Prerequisites

- Arduino IDE
- ESP32 Board Package
- ESP32 connected through USB

Libraries:

- WiFi
- SPIFFS
- ESPAsyncWebServer
- AsyncTCP

---

## Build and Upload

### Upload SPIFFS Files

Upload files located in:

```text
data/
```

to SPIFFS using:

Tools → ESP32 Sketch Data Upload

### Upload Firmware

Compile and upload:

```text
src/HelloWorld_Web_ESP32.ino
```

---

## Usage

1. Power the ESP32
2. Open Serial Monitor
3. Note the assigned IP address

Example:

```text
192.168.1.50
```

4. Open a browser

```text
http://192.168.1.50
```

You should see:

```text
Hello World from ESP32
```

The uptime value updates dynamically using JavaScript without refreshing the page.

---

## Concepts Covered

### Embedded Web Server

Serve static files from SPIFFS.

### HTML/CSS

Build a user interface.

### JavaScript

Update data dynamically.

### AJAX

Request data from the ESP32 without reloading the page.

### REST Endpoint

ESP32 exposes:

```text
/api/status
```

### SPIFFS

Store web assets in flash memory.

---

## Next Tutorial

WelcomeHome_Web_ESP32

Adds:

- GPIO
- PWM
- EEPROM Preferences
- RTC
- WebSocket
- Dynamic Dashboard# HelloWorld Web ESP32

## Overview

The traditional Hello World verifies that a compiler or interpreter is working correctly.

For embedded web development, a more useful first step is to verify that:

- the ESP32 can connect to WiFi
- SPIFFS is working
- a web server can serve files
- JavaScript can communicate with the ESP32

This tutorial implements a minimal web application running directly on an ESP32.

---

## Features

- WiFi connection
- SPIFFS filesystem
- Embedded HTTP server
- HTML/CSS/JavaScript webpage
- AJAX-style updates using JavaScript Fetch API
- Dynamic data exchange without page refresh

---

## System Architecture

<table>
    <tbody>
        <tr>
            <th>INPUTS </th>
            <th>MEMORY</th>
            <td>SPIFFS</td>
            <th>OUTPUTS</th>
        </tr>
        <tr>
            <td rowspan=3>
                Browser Request
            </td>
            <th colspan=2 rowspan=2>ESP32</th>
            <td rowspan=3>
                Web Page
            </td>
        </tr>
        <tr>
        </tr>
        <tr>
            <td colspan=2 rowspan=4>
                Arduino Framework<br>
                WiFi Library<br>
                WebServer
            </td>
        </tr>
        <tr>
            <th>RTC</th>
            <th>INTERFACES</th>
        </tr>
        <tr>
            <td rowspan=2>
                millis()
            </td>
            <td rowspan=2>
                WiFi
            </td>
        </tr>
        <tr>
        </tr>
    </tbody>
</table>

---

## Folder Structure

```text
HelloWorld_Web_ESP32/
│
├── README.md
├── src/
│   └── HelloWorld_Web_ESP32.ino
├── data/
│   ├── index.html
│   ├── style.css
│   └── app.js
└── resources/
```

---

## Prerequisites

- Arduino IDE
- ESP32 Board Package
- ESP32 connected through USB

Libraries:

- WiFi
- SPIFFS
- ESPAsyncWebServer
- AsyncTCP

---

## Build and Upload

### Upload SPIFFS Files

Upload files located in:

```text
data/
```

to SPIFFS using:

Tools → ESP32 Sketch Data Upload

### Upload Firmware

Compile and upload:

```text
src/HelloWorld_Web_ESP32.ino
```

---

## Usage

1. Power the ESP32
2. Open Serial Monitor
3. Note the assigned IP address

Example:

```text
192.168.1.50
```

4. Open a browser

```text
http://192.168.1.50
```

You should see:

```text
Hello World from ESP32
```

The uptime value updates dynamically using JavaScript without refreshing the page.

---

## Concepts Covered

### Embedded Web Server

Serve static files from SPIFFS.

### HTML/CSS

Build a user interface.

### JavaScript

Update data dynamically.

### AJAX

Request data from the ESP32 without reloading the page.

### REST Endpoint

ESP32 exposes:

```text
/api/status
```

### SPIFFS

Store web assets in flash memory.

---

## Next Tutorial

WelcomeHome_Web_ESP32

Adds:

- GPIO
- PWM
- EEPROM Preferences
- RTC
- WebSocket
- Dynamic Dashboard
### SPIFFS

Store web assets in flash memory.

---

## Next Tutorial

WelcomeHome_Web_ESP32

Adds:

- GPIO
- PWM
- EEPROM Preferences
- RTC
- WebSocket
- Dynamic Dashboard