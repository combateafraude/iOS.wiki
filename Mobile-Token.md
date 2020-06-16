This page explains how to generate the mobile token to use with SDKs.

**IMPORTANT**: don't put the raw String token into your apk. If someone perform a reverse engineering in your app will be able to get and use your token generating undue charges.
1. Access https://app.combateafraude.com/ and login;
2. While logged in, click at your email in the upper right of the page and go to Products option;
3. In the Products page, switch to Mobile tab;
4. Click at "Criar chave de acesso" in the center-right of the page;
5. Select what SDKs you want to use and click in "Próximo";
6. The page will show you the _clientId_ and _clientSecret_. With this informations, you can generate the mobile token with the following structure:
![Mobile Token](https://github.com/combateafraude/Android/blob/master/resources/MobileToken%20-%20JWT.jpeg?raw=true)
In words, this structure means the _clientId_ will be the issuer field and the _clientSecret_ will be the JWT sign
PS: if you want to control the token expire date, you can, we validate it in our backend :smile:
## FAQ
Still have questions? Mail to our [Head of Mobile](mailto:frederico.gassen@combateafraude.com)