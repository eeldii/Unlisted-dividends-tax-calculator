# Dividend tax calculator

A browser-based calculator comparing Finnish unlisted-company dividend taxation under current law, the 2027 government budget and parties’ alternative budgets. The calculator includes graphs, calculation details, light and dark themes, and Excel, JSON and print/PDF exports.

## Open locally

Open `index.html` in your browser. The single HTML file includes the calculator, styles and scenario data. No installation, build step, server or API key is required. Select **Suomeksi** or **English** in the header to change the language of the calculator and exports.

## Scenarios

| Scenario | Shareholder dividend rules | Company tax |
| --- | --- | --- |
| Current legislation | Within 8% of the shares’ mathematical value, 25% of the dividend is taxable capital income up to a shared €150,000 annual allowance. Within that 8% limit, 85% of the portion above the allowance is taxable capital income. Above the 8% limit, 75% is taxable earned income. [Finnish Tax Administration](https://www.vero.fi/henkiloasiakkaat/omaisuus/sijoitukset/osingot/osingot-listaamattomasta-yhtiosta/) | 18% for 2027 by default. Choose 20% for 2026 in Company tax & retained profits. [Finnish Tax Administration](https://vero.fi/tietoa-verohallinnosta/uutishuone/verotuksen_muutoksia/yhteisoveroprosentti-alenee-ja-elinkeinotoiminnan-tappioiden-vahentamisaika-pitenee/) |
| SDP | Within 4% of the shares’ mathematical value, 40% is taxable capital income with no euro cap. Above 4%, 75% is taxable earned income. [Budget calculations](https://www.sdp.fi/app/uploads/sites/2/2026/11/laskelmia-sdp-n-vaihtoehtobudjetin-reformien-vaikutuksista.pdf#page=3) | 20%. [Alternative budget, pp. 8–9](https://www.sdp.fi/app/uploads/sites/2/2026/11/sdp-vaihtoehtobudjetti-2027.pdf#page=8) |
| Vihreät | Same dividend parameters as SDP. [Budget calculations](https://www.vihreat.fi/wp-content/uploads/2026/11/Tietopalveluiden-laskelma-vihreat-vaihtoehtobudjetti-2027.pdf#page=4) | 20%. [Alternative budget, p. 26](https://www.vihreat.fi/wp-content/uploads/2026/11/Vihreat_Vaihtoehtobudjetti_2027_WEB.pdf#page=26) |
| Vasemmistoliitto | 85% of the whole dividend is taxable capital income. The party’s proposed progressive national scale and municipal tax are applied to net taxable capital income separately from earned income. [Budget calculations, pp. 3 and 47](https://vasemmisto.fi/wp-content/uploads/2026/11/Laskelmia-vasemmistoliiton-vaihtoehtobudjetin-2027-reformien-vaikutuksista.pdf#page=4) | 20%. [Alternative budget](https://vasemmisto.fi/ohjelmat/vasemmistoliiton-vaihtoehtobudjetti-2027/) |
| Kokoomus | Current-law dividend rules in the shared government budget. | 18%. [Government budget](https://valtioneuvosto.fi/-/orpon-hallitus-talous-kasvaa-ja-hallitus-vauhdittaa-kasvua-tasmatoimilla?languageId=fi_FI) |
| Keskusta | Current-law dividend rules for comparison. The budget gives no replacement shareholder formula. | 20%. [Alternative budget, p. 8](https://keskusta.fi/wp-content/uploads/2026/11/Keskustan-vaihtoehtobudjetti-2027.pdf#page=8) |
| PS | Current-law dividend rules in the shared government budget. | 18%. [Government budget](https://valtioneuvosto.fi/-/orpon-hallitus-talous-kasvaa-ja-hallitus-vauhdittaa-kasvua-tasmatoimilla?languageId=fi_FI) |
| RKP | Current-law dividend rules in the shared government budget. | 18%. [Government budget](https://valtioneuvosto.fi/-/orpon-hallitus-talous-kasvaa-ja-hallitus-vauhdittaa-kasvua-tasmatoimilla?languageId=fi_FI) |
| KD | Current-law dividend rules in the shared government budget. The entrepreneurship programme supports keeping dividend taxation at its current level and discusses a possible simplification without a complete formula. [Entrepreneurship programme, p. 7](https://www.kd.fi/app/uploads/2026/09/yrittajyysohjelma_2026.pdf#page=7) | 18%. [Government budget](https://valtioneuvosto.fi/-/orpon-hallitus-talous-kasvaa-ja-hallitus-vauhdittaa-kasvua-tasmatoimilla?languageId=fi_FI) |
| Liike Nyt | Current-law dividend rules for comparison. The budget announcement gives no replacement shareholder formula. | 20% general rate. The budget also proposes a 15% investment rate and a company tax exemption for the first three financial years of new companies. The scenario calculates the general rate. [Alternative budget announcement](https://www.liikenyt.fi/ajankohtaista/liike-nyt-julkaisi-tnn-oman-vaihtoehtobudjettinsa-ensi-vuodelle) |

The government parties share one budget, so their numbers are identical. Finnwatch’s November 2026 survey records distinct policy positions for Kokoomus, PS, RKP and Keskusta, without a replacement formula for any of the four. [Orpo cabinet](https://valtioneuvosto.fi/hallitukset) · [Finnwatch survey, statement 6](https://finnwatch.org/fi/tutkimukset/verokannat-valokeilaan)

Liberaalipuolue proposes removing the unlisted-dividend tax preference and lowering general capital-income tax. Its published budget gives revenue estimates but leaves individual tax rates and treatment unspecified, so the calculator documents the proposal without assigning a numerical outcome. [Liberaalipuolue budget](https://liberaalipuolue.fi/ratkaisutrahapulaan/)

## Calculation scope

The calculator estimates the added personal tax from a dividend paid to an individual. Other net taxable capital income fills the bands first. The calculator uses your entered incremental rate for taxable earned-income portions. For Vasemmistoliitto, enter your municipal rate in Personal tax settings. The example uses Helsinki’s 2027 rate of 5.30%. [Finnish Tax Administration](https://www.vero.fi/syventavat-vero-ohjeet/paatokset/47465/kuntien-ja-seurakuntien-tuloveroprosentit-vuonna-2027/)

The same gross dividend is used for each scenario. The company tax calculation illustrates the pre-tax profit needed to fund it. These are estimates for comparison. Published rules were checked on 7 December 2026.

## Data and privacy

Calculations and exports run in your browser. Language and light/dark theme preferences are stored locally. JSZip’s license and attribution are in `JSZip-LICENSE.md` and `THIRD_PARTY_NOTICES.md`.
