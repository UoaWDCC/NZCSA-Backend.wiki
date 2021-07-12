# Setting up ngrok
Latipay uses redirect to handle payment, this does not work on localhost so we need to first setup ngrok

1. Download ngrok:
https://dashboard.ngrok.com/get-started/setup

2. Open **2** instances of ngrok.exe (one for server one for client)

3. Set up proxy for server:

`ngrok http 5000`

4. Set up proxy for client:

`ngrok http --host-header=rewrite 3000`