# Kalkulator-sederhana-
kalkulator sederhana 
<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">

  <meta http-equiv="Content-Security-Policy"
    content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; connect-src 'self' https://api.frankfurter.dev; object-src 'none'; base-uri 'none';">

  <title>Kalkulator Lengkap</title>

  <style>
    * { box-sizing: border-box; }

    body {
      max-width: 540px;
      margin: 40px auto;
      padding: 16px;
      font-family: Arial, sans-serif;
      color: #172033;
      background: #eef2ff;
    }

    main {
      padding: 24px;
      border-radius: 14px;
      background: white;
      box-shadow: 0 4px 18px rgba(0, 0, 0, 0.12);
    }

    h1 { margin-top: 0; }

    label {
      display: block;
      margin-top: 16px;
      font-weight: bold;
    }

    input,
    select,
    button {
      width: 100%;
      font: inherit;
    }

    input,
    select {
      margin-top: 6px;
      padding: 11px;
      border: 1px solid #ccd1dc;
      border-radius: 7px;
    }

    .units,
    .operation-grid {
      display: grid;
      gap: 8px;
    }

    .units {
      grid-template-columns: 1fr 44px 1fr;
      align-items: end;
    }

    .operation-grid {
      grid-template-columns: 1fr 82px 1fr;
    }

    .operation-grid input,
    .operation-grid select {
      margin: 0;
    }

    .swap-button {
      width: 44px;
      height: 42px;
      padding: 0;
      border: 1px solid #ccd1dc;
      border-radius: 7px;
      color: #4338ca;
      background: #eef2ff;
      cursor: pointer;
    }

    .convert-button {
      margin-top: 20px;
      padding: 12px;
      border: 0;
      border-radius: 7px;
      color: white;
      background: #4f46e5;
      cursor: pointer;
    }

    .convert-button:disabled {
      cursor: wait;
      opacity: 0.65;
    }

    .result-row {
      display: flex;
      gap: 8px;
      margin-top: 16px;
    }

    #result {
      flex: 1;
      min-width: 0;
      margin: 0;
      padding: 13px;
      border-radius: 7px;
      background: #f3f5ff;
      font-weight: bold;
      overflow-wrap: anywhere;
    }

    #copyButton {
      width: 72px;
      border: 1px solid #ccd1dc;
      border-radius: 7px;
      background: white;
      cursor: pointer;
    }

    #copyButton:disabled {
      cursor: not-allowed;
      opacity: 0.5;
    }

    #note {
      min-height: 18px;
      color: #596579;
      font-size: 13px;
    }

    .history {
      margin-top: 24px;
      padding-top: 16px;
      border-top: 1px solid #e5e7eb;
    }

    .history h2 {
      margin: 0 0 10px;
      font-size: 17px;
    }

    #historyList {
      margin: 0;
      padding-left: 20px;
      color: #475467;
      font-size: 14px;
    }

    #historyList li { margin: 8px 0; }

    .clear-button {
      margin-top: 8px;
      padding: 6px 0;
      border: 0;
      color: #4f46e5;
      background: transparent;
      cursor: pointer;
    }

    [hidden] { display: none !important; }
  </style>
</head>

<body>
  <main>
    <h1>Kalkulator Lengkap</h1>

    <label for="category">Jenis kalkulator</label>
    <select id="category">
      <option value="currency">Mata uang</option>
      <option value="temperature">Suhu</option>
      <option value="distance">Jarak</option>
      <option value="arithmetic">Operasi hitung</option>
    </select>

    <div id="conversionSection">
      <label id="amountLabel" for="amount">Nilai</label>
      <input id="amount" type="number" step="any" placeholder="Contoh: 10">

      <div class="units" id="unitSection">
        <div>
          <label for="fromUnit">Dari</label>
          <select id="fromUnit"></select>
        </div>

        <button class="swap-button" id="swapButton"
          type="button" aria-label="Tukar satuan">&#8644;</button>

        <div>
          <label for="toUnit">Ke</label>
          <select id="toUnit"></select>
        </div>
      </div>

      <button class="convert-button" id="convertButton" type="button">
        Konversi
      </button>
    </div>

    <div id="arithmeticSection" hidden>
      <label>Operasi hitung</label>

      <div class="operation-grid">
        <input id="numberOne" type="number" step="any"
          placeholder="Angka pertama">

        <select id="operation" aria-label="Operator">
          <option value="+">+</option>
          <option value="-">&minus;</option>
          <option value="*">&times;</option>
          <option value="/">&divide;</option>
        </select>

        <input id="numberTwo" type="number" step="any"
          placeholder="Angka kedua">
      </div>

      <button class="convert-button" id="calculateButton" type="button">
        Hitung
      </button>
    </div>

    <div class="result-row">
      <p id="result" aria-live="polite">Hasil akan muncul di sini.</p>
      <button id="copyButton" type="button" disabled>Salin</button>
    </div>

    <p id="note">
      Kurs mata uang diambil dari Frankfurter. Kurs referensi tidak diperbarui setiap detik.
    </p>

    <section class="history">
      <h2>Riwayat Konversi</h2>
      <ol id="historyList"></ol>

      <button class="clear-button" id="clearHistoryButton" type="button">
        Hapus riwayat
      </button>
    </section>
  </main>

  <script>
    const units = {
      currency: {
        IDR: "Rupiah (IDR)",
        USD: "Dolar AS (USD)",
        EUR: "Euro (EUR)",
        JPY: "Yen Jepang (JPY)"
      },
      temperature: {
        C: "Celsius (\u00B0C)",
        F: "Fahrenheit (\u00B0F)",
        K: "Kelvin (K)"
      },
      distance: {
        m: "Meter (m)",
        km: "Kilometer (km)",
        cm: "Sentimeter (cm)",
        mi: "Mil (mi)"
      }
    };

    const meters = {
      m: 1,
      km: 1000,
      cm: 0.01,
      mi: 1609.344
    };

    const CACHE_TTL = 6 * 60 * 60 * 1000;
    const HISTORY_KEY = "kalkulator-konversi-history";
    const MAX_ABS_VALUE = 1e15;
    const memoryCache = new Map();

    const category = document.getElementById("category");
    const amount = document.getElementById("amount");
    const amountLabel = document.getElementById("amountLabel");
    const conversionSection = document.getElementById("conversionSection");
    const arithmeticSection = document.getElementById("arithmeticSection");
    const unitSection = document.getElementById("unitSection");
    const from = document.getElementById("fromUnit");
    const to = document.getElementById("toUnit");
    const result = document.getElementById("result");
    const note = document.getElementById("note");
    const copyButton = document.getElementById("copyButton");
    const convertButton = document.getElementById("convertButton");
    const historyList = document.getElementById("historyList");

    const numberOne = document.getElementById("numberOne");
    const numberTwo = document.getElementById("numberTwo");
    const operation = document.getElementById("operation");

    let lastCopyValue = "";
    let requestNumber = 0;
    let historyTimer;

    function formatNumber(value, isCurrency) {
      return new Intl.NumberFormat("id-ID", {
        maximumFractionDigits: isCurrency ? 2 : 6
      }).format(value);
    }

    function isValidInput(value) {
      return Number.isFinite(value) && Math.abs(value) <= MAX_ABS_VALUE;
    }

    function fillUnits() {
      const type = category.value;
      from.innerHTML = "";
      to.innerHTML = "";

      for (const [code, label] of Object.entries(units[type] || {})) {
        from.add(new Option(label, code));
        to.add(new Option(label, code));
      }

      if (to.options.length > 1) {
        to.selectedIndex = 1;
      }

      if (type === "arithmetic") {
        conversionSection.hidden = true;
        arithmeticSection.hidden = false;
        note.textContent = "Pilih operator dan masukkan kedua angka.";
        updateResult("Masukkan angka untuk mulai menghitung.");
        return;
      }

      conversionSection.hidden = false;
      arithmeticSection.hidden = true;
      unitSection.hidden = false;
      amount.hidden = false;
      amountLabel.hidden = false;

      note.textContent = type === "currency"
        ? "Kurs referensi dari Frankfurter; bukan kurs real-time per detik."
        : "Hasil suhu dan jarak diperbarui otomatis saat angka diketik.";

      updateResult("Hasil akan muncul di sini.");

      if (type !== "currency" && amount.value !== "") {
        convert();
      }
    }

    function readCache(fromCode, toCode) {
      const pair = `${fromCode}:${toCode}`;
      const memoryEntry = memoryCache.get(pair);

      if (memoryEntry && Date.now() - memoryEntry.cachedAt < CACHE_TTL) {
        return memoryEntry;
      }

      try {
        const latestDate = sessionStorage.getItem(`fx-latest:${pair}`);
        if (!latestDate) return null;

        const stored = sessionStorage.getItem(`fx:${pair}:${latestDate}`);
        if (!stored) return null;

        const entry = JSON.parse(stored);

        if (!entry || Date.now() - entry.cachedAt >= CACHE_TTL) {
          return null;
        }

        memoryCache.set(pair, entry);
        return entry;
      } catch {
        return null;
      }
    }

    function saveCache(fromCode, toCode, entry) {
      const pair = `${fromCode}:${toCode}`;
      memoryCache.set(pair, entry);

      try {
        sessionStorage.setItem(`fx:${pair}:${entry.date}`, JSON.stringify(entry));
        sessionStorage.setItem(`fx-latest:${pair}`, entry.date);
      } catch {
        // Kalkulator tetap berfungsi jika penyimpanan tidak tersedia.
      }
    }

    async function getExchangeRate(fromCode, toCode) {
      const allowedCurrencies = Object.keys(units.currency);

      if (!allowedCurrencies.includes(fromCode) ||
          !allowedCurrencies.includes(toCode)) {
        throw new Error("Pilihan mata uang tidak valid.");
      }

      const cached = readCache(fromCode, toCode);
      if (cached) return cached;

      const url = new URL("https://api.frankfurter.dev/v1/latest");
      url.searchParams.set("base", fromCode);
      url.searchParams.set("symbols", toCode);

      const controller = new AbortController();
      const timeoutId = setTimeout(() => controller.abort(), 8000);

      try {
        const response = await fetch(url, {
          signal: controller.signal,
          headers: { Accept: "application/json" }
        });

        if (!response.ok) {
          throw new Error("Layanan kurs tidak merespons.");
        }

        const data = await response.json();
        const rate = data.rates?.[toCode];

        if (
          typeof rate !== "number" ||
          !Number.isFinite(rate) ||
          rate <= 0 ||
          typeof data.date !== "string"
        ) {
          throw new Error("Data kurs tidak valid.");
        }

        const entry = {
          rate,
          date: data.date,
          cachedAt: Date.now()
        };

        saveCache(fromCode, toCode, entry);
        return entry;
      } catch (error) {
        if (error.name === "AbortError") {
          throw new Error("Permintaan kurs terlalu lama.");
        }

        throw error;
      } finally {
        clearTimeout(timeoutId);
      }
    }

    function updateResult(text, copyValue = "") {
      result.textContent = text;
      lastCopyValue = copyValue;
      copyButton.disabled = !copyValue;
    }

    function addToHistory(text) {
      try {
        const history = JSON.parse(
          localStorage.getItem(HISTORY_KEY) || "[]"
        );

        history.unshift({
          text,
          time: new Date().toLocaleTimeString("id-ID", {
            hour: "2-digit",
            minute: "2-digit"
          })
        });

        localStorage.setItem(
          HISTORY_KEY,
          JSON.stringify(history.slice(0, 5))
        );

        renderHistory();
      } catch {
        // Riwayat bersifat opsional.
      }
    }

    function scheduleHistory(text) {
      clearTimeout(historyTimer);
      historyTimer = setTimeout(() => addToHistory(text), 800);
    }

    function renderHistory() {
      historyList.innerHTML = "";

      try {
        const history = JSON.parse(
          localStorage.getItem(HISTORY_KEY) || "[]"
        );

        history.forEach(item => {
          const li = document.createElement("li");
          li.textContent = `${item.text} \u2014 ${item.time}`;
          historyList.appendChild(li);
        });
      } catch {
        historyList.textContent = "Riwayat tidak dapat dibaca.";
      }
    }

    function calculateArithmetic() {
      if (numberOne.value.trim() === "" || numberTwo.value.trim() === "") {
        updateResult("Masukkan kedua angka.");
        return;
      }

      const first = Number(numberOne.value);
      const second = Number(numberTwo.value);

      if (!isValidInput(first) || !isValidInput(second)) {
        updateResult("Angka tidak valid atau terlalu besar.");
        return;
      }

      let answer;

      switch (operation.value) {
        case "+":
          answer = first + second;
          break;

        case "-":
          answer = first - second;
          break;

        case "*":
          answer = first * second;
          break;

        case "/":
          if (second === 0) {
            updateResult("Tidak dapat dibagi dengan nol.");
            return;
          }
          answer = first / second;
          break;
      }

      if (!isValidInput(answer)) {
        updateResult("Hasil terlalu besar.");
        return;
      }

      const formatted = formatNumber(answer, false);

      const symbol = {
        "+": "+",
        "-": "\u2212",
        "*": "\u00D7",
        "/": "\u00F7"
      }[operation.value];

      updateResult(`Hasil: ${formatted}`, formatted);
      scheduleHistory(
        `${formatNumber(first, false)} ${symbol} ${formatNumber(second, false)} \u2192 ${formatted}`
      );
    }

    async function convert() {
      const currentRequest = ++requestNumber;
      const value = Number(amount.value);

      if (amount.value.trim() === "" || !isValidInput(value)) {
        updateResult(
          "Masukkan angka valid maksimal 1.000.000.000.000.000."
        );
        return;
      }

      const type = category.value;
      const source = from.value;
      const target = to.value;

      if (type === "distance" && value < 0) {
        updateResult("Jarak tidak boleh bernilai negatif.");
        return;
      }

      if (
        type === "temperature" &&
        (
          (source === "C" && value < -273.15) ||
          (source === "F" && value < -459.67) ||
          (source === "K" && value < 0)
        )
      ) {
        updateResult("Suhu tidak boleh berada di bawah nol mutlak.");
        return;
      }

      const isFetchingCurrency =
        type === "currency" && source !== target;

      if (isFetchingCurrency) {
        convertButton.disabled = true;
        convertButton.textContent = "Mengambil kurs...";
        result.textContent = "Mengambil kurs terbaru...";
      }

      try {
        let converted;

        if (type === "currency") {
          let rate = 1;
          let rateDate = "";

          if (source !== target) {
            const exchange = await getExchangeRate(source, target);

            if (currentRequest !== requestNumber) return;

            rate = exchange.rate;
            rateDate = exchange.date;
          }

          converted = value * rate;

          if (!isValidInput(converted)) {
            updateResult("Hasil konversi terlalu besar.");
            return;
          }

          const formatted = formatNumber(converted, true);
          const output = rateDate
            ? `${formatted} ${target} (kurs per ${rateDate})`
            : `${formatted} ${target}`;

          updateResult(output, formatted);
          addToHistory(
            `${formatNumber(value, true)} ${source} \u2192 ${formatted} ${target}`
          );

          return;
        }

        if (type === "temperature") {
          let celsius = value;

          if (source === "F") celsius = (value - 32) * 5 / 9;
          if (source === "K") celsius = value - 273.15;

          converted = celsius;

          if (target === "F") converted = celsius * 9 / 5 + 32;
          if (target === "K") converted = celsius + 273.15;
        } else {
          converted = value * meters[source] / meters[target];
        }

        if (!isValidInput(converted)) {
          updateResult("Hasil konversi terlalu besar.");
          return;
        }

        const formatted = formatNumber(converted, false);
        const output = `${formatted} ${target}`;

        updateResult(output, formatted);
        scheduleHistory(
          `${formatNumber(value, false)} ${source} \u2192 ${output}`
        );
      } catch (error) {
        if (currentRequest === requestNumber) {
          updateResult(`Gagal: ${error.message}`);
        }
      } finally {
        if (isFetchingCurrency) {
          convertButton.disabled = false;
          convertButton.textContent = "Konversi";
        }
      }
    }

    category.addEventListener("change", fillUnits);

    convertButton.addEventListener("click", convert);

    document.getElementById("swapButton").addEventListener("click", () => {
      const previousFrom = from.value;
      from.value = to.value;
      to.value = previousFrom;

      if (amount.value !== "") convert();
    });

    amount.addEventListener("input", () => {
      if (category.value !== "currency") convert();
    });

    amount.addEventListener("keydown", event => {
      if (event.key === "Enter") convert();
    });

    [numberOne, numberTwo, operation].forEach(element => {
      element.addEventListener("input", () => {
        if (category.value === "arithmetic") {
          calculateArithmetic();
        }
      });
    });

    [numberOne, numberTwo].forEach(element => {
      element.addEventListener("keydown", event => {
        if (event.key === "Enter") calculateArithmetic();
      });
    });

    document.getElementById("calculateButton")
      .addEventListener("click", calculateArithmetic);

    copyButton.addEventListener("click", async () => {
      if (!lastCopyValue) return;

      try {
        await navigator.clipboard.writeText(lastCopyValue);
        copyButton.textContent = "Tersalin!";
      } catch {
        copyButton.textContent = "Gagal";
      }

      setTimeout(() => {
        copyButton.textContent = "Salin";
      }, 1200);
    });

    document.getElementById("clearHistoryButton").addEventListener("click", () => {
      localStorage.removeItem(HISTORY_KEY);
      renderHistory();
    });

    fillUnits();
    renderHistory();
  </script>
</body>
</html>
