# 💱 Currency Converter 

A simple, fast, and feature rich currency conversion tool built using vanilla **HTML, CSS, and JavaScript**. It uses free, public APIs to fetch real time exchange rates and country flags.

---

## ✨ Features

* **Real-time Exchange Rates:** Fetches the latest exchange rates using the **Open Exchange Rates API (open.er-api.com)**.
* **Country Flags:** Visually appealing interface using country flags fetched from **Flags API (flagsapi.com)**.
* **Instant Conversion:** Conversion calculation updates instantly upon changing the amount, "From" currency, or "To" currency.
* **Swap Functionality:** A dedicated button to quickly swap the "From" and "To" currencies.
* **Wide Currency Support:** Supports over 160 world currencies.
* **Common Currency Symbols Supported:**
    * **Dollar:** $ (USD, CAD, AUD, etc.)
    * **Euro:** € (EUR)
    * **Pound:** £ (GBP)
    * **Yen/Yuan:** ¥ (JPY, CNY)
    * **Indian Rupee:** ₹ (INR)
    * **Russian Ruble:** ₽ (RUB)

---

## 🛠️ Technology Stack

This project is built purely on client-side technologies:

* **HTML5:** Structure and content.
* **CSS3:** Styling and layout.
* **JavaScript (ES6+):** Core logic, API fetching, and DOM manipulation.

### APIs Used

* **Exchange Rates:** [https://open.er-api.com/](https://open.er-api.com/) (Used for the base URL `https://open.er-api.com/v6/latest/`)
* **Flags:** [https://flagsapi.com/](https://flagsapi.com/) (Used to dynamically display flag images based on selected currency code)

---

## 🚀 Getting Started

This project is entirely client-side, meaning it runs directly in your web browser and **does not require any local server environment (like Node.js or Python)** for deployment.

### Installation & Setup

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/currency-converter.git](https://github.com/your-username/currency-converter.git)
    cd currency-converter
    ```

2.  **Run the Application:**
    * Simply open the **`index.html`** file in your preferred web browser.

> **Note:** Since this project uses free, publicly accessible APIs, **no API keys are required** for setup.

---

## 💡 Usage

1.  Open the application in your browser.
2.  The dropdowns will automatically populate, defaulting to **USD** (From) and **INR** (To).
3.  Enter the amount you wish to convert into the input box.
4.  Change the **From** or **To** currency using the dropdowns, or click the **Swap button** 
5.  The conversion result will be displayed in the message area below the input fields.

---

