<p align="center">
  <img src="orivexy-verify.gif" alt="ORIVEXY Verify in fifteen seconds: an invoice arrives by email, its account is checked against the bank certificate and two people sign" width="820">
</p>

<h2 align="center">Check every supplier's IBAN in Odoo before you pay</h2>

<p align="center">
  <img alt="Odoo 16 to 20" src="https://img.shields.io/badge/Odoo-16%20%C2%B7%2017%20%C2%B7%2018%20%C2%B7%2019%20%C2%B7%2020-714B67">
  <img alt="Self-hosted or Odoo.sh" src="https://img.shields.io/badge/runs%20on-self--hosted%20%C2%B7%20Odoo.sh-0F2747">
  <img alt="449.99 euros one-time" src="https://img.shields.io/badge/%E2%82%AC449.99-one--time-B7791F">
</p>

<p align="center">
  <a href="https://apps.odoo.com/apps/modules/18.0/orivexy_payments"><b>Buy on Odoo Apps</b></a>
  &nbsp;·&nbsp; <a href="mailto:ericmunizgeneb@gmail.com?subject=ORIVEXY%20Verify%20demo"><b>Ask for a demo</b></a>
  &nbsp;·&nbsp; <a href="https://orivexy.github.io/">Website</a>
  &nbsp;·&nbsp; <a href="#en-español">En español</a>
</p>

**ORIVEXY Verify** is an Odoo module for companies that pay suppliers by bank transfer. It stops the fraud that comes as
an ordinary email: *“we have changed our bank account”*. Every payment is a ticket. Before anyone signs, the IBAN of the
invoice is compared with the bank certificate of that supplier. Two different people sign the same version, and only
then is it authorised.

## How it works

| 1 · Ticket | 2 · Validate | 3 · Two signatures | 4 · Authorised |
|---|---|---|---|
| The request with its invoice, amount and supplier, by hand or from an email. | Each file's IBAN against the supplier's bank certificate. | Two named people approve the same version, never the same one twice. | The ticket keeps who signed, when and the fingerprint of what was signed. |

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

## Your bank and ORIVEXY Verify

They do different jobs, and they work together.

| | Your bank | ORIVEXY Verify |
|---|---|---|
| **What it compares** | The payee's name with the IBAN's holder | The IBAN and the holder with the bank certificate you keep |
| **When** | When you send the transfer | Before anyone signs |
| **Batches** | A company can opt out of the check | The account of every payment is checked |
| **Two different signers** | Depends on your bank | Always |
| **Who decided what** | Not kept in your Odoo | Kept in your Odoo, and it cannot be edited there |
| **Asks the supplier's bank** | Yes | No: it uses the certificates you upload |

## Your data

Tickets, invoices, certificates and signatures stay in your Odoo, and nothing is sent to ORIVEXY. If you connect a
company mailbox, your Odoo connects to that mail provider with the account you set up.

## En español

**Comprueba el IBAN de cada proveedor en Odoo antes de pagar.** Cada pago es un ticket: la cuenta de la factura se
compara con el certificado del banco, firman dos personas distintas y solo entonces queda autorizado. Odoo 16 a 20,
en servidor propio u Odoo.sh. 449,99 €, una vez por versión de Odoo.
[Pedir una demo](mailto:ericmunizgeneb@gmail.com?subject=Demo%20de%20ORIVEXY%20Verify) ·
[Web en español](https://orivexy.github.io/es/) · [Guía de instalación en vídeo](https://orivexy.github.io/odoo-sh/)

## Who is behind it

I'm **Eric Muñiz**, from Barcelona. I designed and wrote ORIVEXY Verify, and if you write to me, I'm the one who answers.
[LinkedIn](https://www.linkedin.com/in/ericmuniz/) · ericmunizgeneb@gmail.com

<sub>Website in [English](https://orivexy.github.io/), [Español](https://orivexy.github.io/es/) and
[Català](https://orivexy.github.io/ca/). Screenshots with fictitious data. ORIVEXY Verify compares payments with the
certificates you upload; it does not query the bank or prove that a certificate is authentic, and a signature in it is an
authorisation record, not a qualified electronic signature.</sub>
