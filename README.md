# DataMart — Data Bundle Store

A responsive yellow-and-black storefront for non-expiring MTN, Telecel, and AirtelTigo data bundles in Ghana.

## Run locally

Open `index.html` in a browser. No build step or dependencies are required.

## Order flow

Customers select a network and bundle, enter the data receiver number, payment number, and an order approval PIN, then submit. The page opens the customer's email app with an order addressed to `UnlimitedDataBundle154@gmail.com`; the customer must review and send it. The seller confirms payment and contacts the customer to deliver the bundle.

This static site does not send notifications on its own or process payments. Direct automatic email notifications require a backend or email provider integration. The order PIN is not a Mobile Money PIN; customers should never provide a payment PIN or banking password.
