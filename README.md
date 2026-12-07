<p align="center">
  <img src="orivexy-verify.gif" alt="ORIVEXY Verify: pay the right person. The IBAN of each invoice compared with the bank certificate" width="760">
</p>

<h2 align="center">ORIVEXY Verify — pay the right person</h2>

<p align="center">
  <img alt="Odoo 15 to 20" src="https://img.shields.io/badge/Odoo-15%20%C2%B7%2016%20%C2%B7%2017%20%C2%B7%2018%20%C2%B7%2019%20%C2%B7%2020-714B67">
  <img alt="Self-hosted or Odoo.sh" src="https://img.shields.io/badge/runs%20on-self--hosted%20%C2%B7%20Odoo.sh-0F2747">
  <img alt="No external calls" src="https://img.shields.io/badge/data-stays%20in%20your%20Odoo-0E6B3C">
  <img alt="449.99 euros one-time" src="https://img.shields.io/badge/%E2%82%AC449.99-one--time-B7791F">
</p>

<p align="center">
  <a href="https://apps.odoo.com/apps/modules/18.0/orivexy_payments"><b>Odoo Apps · €449.99 one-time</b></a>
  &nbsp;·&nbsp; Odoo 15 · 16 · 17 · 18 · 19 · 20
  &nbsp;·&nbsp; <a href="https://orivexy.github.io/">Website</a>
</p>

An Odoo module for companies that pay suppliers by bank transfer. Every payment is a ticket: before anyone signs,
the IBAN of the invoice is compared with the bank's ownership certificate of that supplier. Two different people
sign the same version, and only then the SEPA file exists. Everything runs inside your Odoo: no bank data leaves
your server and the module sends no emails.

**Paga a quien toca.** Cada pago es un ticket: el IBAN de la factura se compara con el certificado de titularidad
del banco, firman dos personas distintas y solo entonces sale el fichero SEPA. Todo dentro de tu Odoo.

### How it works

| 1 · Ticket | 2 · Validate | 3 · Two signatures | 4 · SEPA file |
|---|---|---|---|
| The request with its invoice, amount and supplier. | Each file's IBAN against the supplier's bank certificate. | Two named people approve the same version, never the same one twice. | pain.001 for the bank, checked against the ISO 20022 schema. |

<p align="center">
  <img src="verify-ticket.jpg" alt="A payment ticket waiting for its second signature, with the validator and the history" width="900">
</p>

<table>
  <tr>
    <td width="50%"><img src="verify-correct.jpg" alt="Everything is correct: the account of the invoice is the one in the bank certificate"></td>
    <td width="50%"><img src="verify-mismatch.jpg" alt="An account does not match: the invoice asks to pay an account that is not the certified one"></td>
  </tr>
  <tr>
    <td align="center">Same account as the certificate: ask for the signatures.</td>
    <td align="center">Another account: do not pay until the supplier confirms it.</td>
  </tr>
</table>

<p align="center">
  <img src="verify-screenshot.jpg" alt="A screenshot uploaded to a ticket: a window asks for its holder and IBAN" width="640"><br>
  <sub>An image is never trusted blindly: it asks for its holder and IBAN when it is uploaded.</sub>
</p>

| | |
|---|---|
| 🧩 Odoo Apps | [ORIVEXY Verify · €449.99 one-time](https://apps.odoo.com/apps/modules/18.0/orivexy_payments) |
| 🌐 Website | [English](https://orivexy.github.io/) · [Español](https://orivexy.github.io/es/) · [Català](https://orivexy.github.io/ca/) |
| 📘 Odoo.sh installation | [Guide](https://orivexy.github.io/odoo-sh/) |
| ✉️ Contact | ericmunizgeneb@gmail.com |

<sub>Screenshots with fictitious data. ORIVEXY Verify compares payments with the certificates you upload; it does not
query the bank, and a signature in it is an authorisation record, not a qualified electronic signature.</sub>
