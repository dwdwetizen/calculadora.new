# Configuração Google — LocalWay

## 1. Google Places API (New)
Ative no Google Cloud:
- Places API (New)
- Billing da conta

Na Vercel, adicione:

```env
GOOGLE_PLACES_API_KEY=sua_chave
```

Essa chave é usada somente no servidor para:
- autocomplete de empresas;
- detalhes do perfil;
- telefone, site, avaliações e categoria;
- foto principal do perfil.

## 2. Google Ads API — volume real de buscas
A Places API não fornece volume de busca. O volume vem do Planejador de Palavras-chave pela Google Ads API.

Adicione na Vercel:

```env
GOOGLE_ADS_DEVELOPER_TOKEN=
GOOGLE_ADS_CUSTOMER_ID=
GOOGLE_ADS_LOGIN_CUSTOMER_ID=
GOOGLE_ADS_CLIENT_ID=
GOOGLE_ADS_CLIENT_SECRET=
GOOGLE_ADS_REFRESH_TOKEN=
GOOGLE_ADS_GEO_TARGET_ID=2076
GOOGLE_ADS_GEO_TARGET_LABEL=Brasil
GOOGLE_ADS_LANGUAGE_ID=1014
```

Para dados locais, substitua `GOOGLE_ADS_GEO_TARGET_ID` pelo ID oficial da cidade/região desejada e altere o rótulo. O valor `2076` representa Brasil, portanto não é uma medição exclusiva de Fortaleza.

## 3. Depois de configurar
1. Faça commit e push para o GitHub.
2. Confirme as variáveis em Vercel > Project Settings > Environment Variables.
3. Faça um novo deploy.
4. Pesquise uma empresa.
5. Selecione ou digite o segmento.
6. O volume mensal será preenchido automaticamente e identificado como dado do Google Ads.

## Segurança
Não coloque nenhuma chave em arquivos enviados ao GitHub. Use apenas variáveis de ambiente da Vercel.
