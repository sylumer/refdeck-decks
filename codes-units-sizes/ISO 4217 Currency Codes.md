---
theme: default
version: 1.0
tags: [iso, currency, reference]
---

# ISO 4217 Currency Codes

Alpha (3-letter) and numeric (3-digit) currency codes, common symbols, and "minor unit" (decimal places) for the currencies you'll actually run into in code, invoices, or exchange-rate feeds. Alpha codes are what payment APIs and price fields use (`USD`, `JPY`); the numeric code shows up in EDI/ISO 20022 contexts; the minor unit tells you how many decimal places that currency's smallest unit actually has — and it's not always 2.

> This is a curated subset (~50 of the ~180 currently-assigned ISO 4217 currencies) covering major and commonly-integrated currencies, not the full list — double-check against the current SIX Group ISO 4217 Maintenance Agency list before treating any row as authoritative for a compliance/payments use case. Codes get added, retired, and reassigned as currencies change.

Type in the box below to filter by currency name or code.

<input type="text" id="ccyFilter" class="refdeck-ccy-filter" placeholder="Filter (e.g. dollar, JPY, 3)" autocomplete="off" />

<table id="ccyTable" class="refdeck-ccy-table">
<thead><tr><th>Currency</th><th>Code</th><th>Numeric</th><th>Symbol</th><th>Minor unit</th></tr></thead>
<tbody>
<tr><td>US Dollar</td><td>USD</td><td>840</td><td>$</td><td>2</td></tr>
<tr><td>Euro</td><td>EUR</td><td>978</td><td>€</td><td>2</td></tr>
<tr><td>Pound Sterling</td><td>GBP</td><td>826</td><td>£</td><td>2</td></tr>
<tr><td>Japanese Yen</td><td>JPY</td><td>392</td><td>¥</td><td>0</td></tr>
<tr><td>Swiss Franc</td><td>CHF</td><td>756</td><td>CHF</td><td>2</td></tr>
<tr><td>Canadian Dollar</td><td>CAD</td><td>124</td><td>$</td><td>2</td></tr>
<tr><td>Australian Dollar</td><td>AUD</td><td>036</td><td>$</td><td>2</td></tr>
<tr><td>New Zealand Dollar</td><td>NZD</td><td>554</td><td>$</td><td>2</td></tr>
<tr><td>Chinese Yuan Renminbi</td><td>CNY</td><td>156</td><td>¥</td><td>2</td></tr>
<tr><td>Hong Kong Dollar</td><td>HKD</td><td>344</td><td>$</td><td>2</td></tr>
<tr><td>Singapore Dollar</td><td>SGD</td><td>702</td><td>$</td><td>2</td></tr>
<tr><td>Indian Rupee</td><td>INR</td><td>356</td><td>₹</td><td>2</td></tr>
<tr><td>South Korean Won</td><td>KRW</td><td>410</td><td>₩</td><td>0</td></tr>
<tr><td>Mexican Peso</td><td>MXN</td><td>484</td><td>$</td><td>2</td></tr>
<tr><td>Brazilian Real</td><td>BRL</td><td>986</td><td>R$</td><td>2</td></tr>
<tr><td>South African Rand</td><td>ZAR</td><td>710</td><td>R</td><td>2</td></tr>
<tr><td>Russian Ruble</td><td>RUB</td><td>643</td><td>₽</td><td>2</td></tr>
<tr><td>Turkish Lira</td><td>TRY</td><td>949</td><td>₺</td><td>2</td></tr>
<tr><td>Swedish Krona</td><td>SEK</td><td>752</td><td>kr</td><td>2</td></tr>
<tr><td>Norwegian Krone</td><td>NOK</td><td>578</td><td>kr</td><td>2</td></tr>
<tr><td>Danish Krone</td><td>DKK</td><td>208</td><td>kr</td><td>2</td></tr>
<tr><td>Icelandic Króna</td><td>ISK</td><td>352</td><td>kr</td><td>0</td></tr>
<tr><td>Polish Złoty</td><td>PLN</td><td>985</td><td>zł</td><td>2</td></tr>
<tr><td>Czech Koruna</td><td>CZK</td><td>203</td><td>Kč</td><td>2</td></tr>
<tr><td>Hungarian Forint</td><td>HUF</td><td>348</td><td>Ft</td><td>2</td></tr>
<tr><td>Israeli New Shekel</td><td>ILS</td><td>376</td><td>₪</td><td>2</td></tr>
<tr><td>UAE Dirham</td><td>AED</td><td>784</td><td>د.إ</td><td>2</td></tr>
<tr><td>Saudi Riyal</td><td>SAR</td><td>682</td><td>﷼</td><td>2</td></tr>
<tr><td>Thai Baht</td><td>THB</td><td>764</td><td>฿</td><td>2</td></tr>
<tr><td>Indonesian Rupiah</td><td>IDR</td><td>360</td><td>Rp</td><td>2</td></tr>
<tr><td>Malaysian Ringgit</td><td>MYR</td><td>458</td><td>RM</td><td>2</td></tr>
<tr><td>Philippine Peso</td><td>PHP</td><td>608</td><td>₱</td><td>2</td></tr>
<tr><td>Vietnamese Đồng</td><td>VND</td><td>704</td><td>₫</td><td>0</td></tr>
<tr><td>Pakistani Rupee</td><td>PKR</td><td>586</td><td>₨</td><td>2</td></tr>
<tr><td>Bangladeshi Taka</td><td>BDT</td><td>050</td><td>৳</td><td>2</td></tr>
<tr><td>Egyptian Pound</td><td>EGP</td><td>818</td><td>£</td><td>2</td></tr>
<tr><td>Nigerian Naira</td><td>NGN</td><td>566</td><td>₦</td><td>2</td></tr>
<tr><td>Kenyan Shilling</td><td>KES</td><td>404</td><td>KSh</td><td>2</td></tr>
<tr><td>Argentine Peso</td><td>ARS</td><td>032</td><td>$</td><td>2</td></tr>
<tr><td>Chilean Peso</td><td>CLP</td><td>152</td><td>$</td><td>0</td></tr>
<tr><td>Colombian Peso</td><td>COP</td><td>170</td><td>$</td><td>2</td></tr>
<tr><td>Peruvian Sol</td><td>PEN</td><td>604</td><td>S/</td><td>2</td></tr>
<tr><td>Ukrainian Hryvnia</td><td>UAH</td><td>980</td><td>₴</td><td>2</td></tr>
<tr><td>Kuwaiti Dinar</td><td>KWD</td><td>414</td><td>د.ك</td><td>3</td></tr>
<tr><td>Bahraini Dinar</td><td>BHD</td><td>048</td><td>.د.ب</td><td>3</td></tr>
<tr><td>Omani Rial</td><td>OMR</td><td>512</td><td>﷼</td><td>3</td></tr>
<tr><td>Jordanian Dinar</td><td>JOD</td><td>400</td><td>د.ا</td><td>3</td></tr>
</tbody>
</table>

<p id="ccyEmpty" class="refdeck-ccy-empty" hidden>No currencies match that filter.</p>

<style>
.refdeck-ccy-filter {
  width: 100%;
  box-sizing: border-box;
  font: inherit;
  padding: 0.5em 0.7em;
  margin: 0.5em 0 0.8em;
  border-radius: 6px;
  border: 1px solid rgba(127, 127, 127, 0.35);
  background: rgba(127, 127, 127, 0.06);
  color: inherit;
}
.refdeck-ccy-table {
  width: 100%;
  border-collapse: collapse;
  font-size: 0.92em;
}
.refdeck-ccy-table th,
.refdeck-ccy-table td {
  text-align: left;
  padding: 0.3em 0.6em;
  border-bottom: 1px solid rgba(127, 127, 127, 0.2);
}
.refdeck-ccy-table th {
  border-bottom: 2px solid rgba(127, 127, 127, 0.4);
}
.refdeck-ccy-table tbody tr:hover {
  background: rgba(127, 127, 127, 0.08);
}
.refdeck-ccy-empty {
  opacity: 0.7;
  font-style: italic;
}
</style>

<script>
(function () {
  var input = document.getElementById("ccyFilter");
  var rows = Array.prototype.slice.call(document.querySelectorAll("#ccyTable tbody tr"));
  var empty = document.getElementById("ccyEmpty");

  input.addEventListener("input", function () {
    var q = input.value.trim().toLowerCase();
    var visible = 0;
    rows.forEach(function (row) {
      var match = q === "" || row.textContent.toLowerCase().indexOf(q) !== -1;
      row.hidden = !match;
      if (match) visible++;
    });
    empty.hidden = visible !== 0;
  });
})();
</script>

## Why the minor unit isn't always 2

The "minor unit" is how many decimal places separate the currency from its smallest subdivision (cents, pence, fils...) — most currencies use 2, but it's genuinely not universal:

- **0 decimal places**: JPY, KRW, VND, CLP, ISK — these currencies have no minor unit in everyday use; `¥1000` means exactly 1000 yen, not 1000.00.
- **3 decimal places**: KWD, BHD, OMR, JOD (and a few others, such as IQD, LYD and TND) — a price of `5.500` Kuwaiti dinar is a normal, exact amount, not a rounding artefact.

Getting this wrong is a classic payments bug: multiplying/dividing by 100 unconditionally to convert between major and minor units silently corrupts amounts in 0- and 3-decimal currencies.

## Structure of an ISO 4217 code

The alpha-3 code is (almost always) the ISO 3166-1 alpha-2 country code plus one letter for the currency name — e.g. `US` + `D` (Dollar) = `USD`, `GB` + `P` (Pound) = `GBP`. Supranational currencies break this pattern (`EUR`, `XDR` for IMF Special Drawing Rights).
