# International dialing codes

How to dial every country from abroad: the calling code, what happens to the national trunk prefix (the leading 0 most countries use at home), and a real example number in both its local and international form, for **241 destinations**.

It is the open dataset behind [InternationalCall.co's dialing reference](https://internationalcall.co/call/international-dialing-codes), where each country with a guide links to it below. The numbering facts come from Google's [libphonenumber](https://github.com/google/libphonenumber) metadata, checked against each country's own numbering plan where the two disagree (Brazil and Colombia keep no trunk prefix, for example).

- `dialing-codes.csv` and `dialing-codes.json`: the same 241 records.
- Fields: `country`, `iso2`, `callingCode`, `dialCode`, `exampleLocal`, `exampleInternational`, `trunkAction` (`drop`, `keep` or `none`), `trunkPrefix`, `trunkApplies`, `trunkRule` (the rule in one sentence) and `guide` (the country's dialing guide, when there is one).
- Archived with a DOI on Zenodo: [10.5281/zenodo.23105930](https://doi.org/10.5281/zenodo.23105930).
- Generated 2026-11-27 from the live dataset. The live, always-current version is at [https://internationalcall.co/call/international-dialing-codes/data](https://internationalcall.co/call/international-dialing-codes/data) (JSON, or `?format=csv`).

## Related dataset

Dialing the code is half of it; the other half is knowing which number to dial. [Calling home from abroad](https://github.com/founden-bot/calling-home-from-abroad) lists the numbers banks, tax offices, pension agencies, immigration services and consulates publish for people calling from outside their country (1,079 lines from 91 countries, each read on the organisation's own website), browsable at [internationalcall.co/call/from-abroad](https://internationalcall.co/call/from-abroad).

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, including commercially, with credit to "InternationalCall.co" and a link to https://internationalcall.co/call/international-dialing-codes.

## The table

| Country | Code | From abroad | Example |
|---|---|---|---|
| Afghanistan | +93 | Drop the leading 0 when calling from abroad. | `+93 70 123 4567` |
| Åland Islands | +358 | Drop the leading 0 when calling from abroad. | `+358 41 2345678` |
| [Albania](https://internationalcall.co/call/albania) | +355 | Drop the leading 0 when calling from abroad. | `+355 67 212 3456` |
| Algeria | +213 | Drop the leading 0 when calling from abroad. | `+213 551 23 45 67` |
| [American Samoa](https://internationalcall.co/call/american-samoa) | +1 | No trunk prefix: dial the number exactly as written. | `+1 684 733 1234` |
| [Andorra](https://internationalcall.co/call/andorra) | +376 | No trunk prefix: dial the number exactly as written. | `+376 312 345` |
| [Angola](https://internationalcall.co/call/angola) | +244 | No trunk prefix: dial the number exactly as written. | `+244 923 123 456` |
| [Anguilla](https://internationalcall.co/call/anguilla) | +1 | No trunk prefix: dial the number exactly as written. | `+1 264 235 1234` |
| Antigua & Barbuda | +1 | No trunk prefix: dial the number exactly as written. | `+1 268 464 1234` |
| [Argentina](https://internationalcall.co/call/argentina) | +54 | Written more than one way locally: dial the international form shown. | `+54 9 11 2345 6789` |
| [Armenia](https://internationalcall.co/call/armenia) | +374 | Drop the leading 0 when calling from abroad. | `+374 77 123456` |
| [Aruba](https://internationalcall.co/call/aruba) | +297 | No trunk prefix: dial the number exactly as written. | `+297 560 1234` |
| Ascension Island | +247 | No trunk prefix: dial the number exactly as written. | `+247 40123` |
| [Australia](https://internationalcall.co/call/australia) | +61 | Drop the leading 0 when calling from abroad. | `+61 412 345 678` |
| [Austria](https://internationalcall.co/call/austria) | +43 | Drop the leading 0 when calling from abroad. | `+43 664 123456` |
| Azerbaijan | +994 | Drop the leading 0 when calling from abroad. | `+994 40 123 45 67` |
| [Bahamas](https://internationalcall.co/call/bahamas) | +1 | No trunk prefix: dial the number exactly as written. | `+1 242 359 1234` |
| [Bahrain](https://internationalcall.co/call/bahrain) | +973 | No trunk prefix: dial the number exactly as written. | `+973 3600 1234` |
| [Bangladesh](https://internationalcall.co/call/bangladesh) | +880 | Drop the leading 0 when calling from abroad. | `+880 1812 345678` |
| [Barbados](https://internationalcall.co/call/barbados) | +1 | No trunk prefix: dial the number exactly as written. | `+1 246 250 1234` |
| Belarus | +375 | Drop the leading 80 when calling from abroad. | `+375 29 491 19 11` |
| [Belgium](https://internationalcall.co/call/belgium) | +32 | Drop the leading 0 when calling from abroad. | `+32 450 00 12 34` |
| Belize | +501 | No trunk prefix: dial the number exactly as written. | `+501 622 1234` |
| [Benin](https://internationalcall.co/call/benin) | +229 | No trunk prefix: dial the number exactly as written. | `+229 01 95 12 34 56` |
| [Bermuda](https://internationalcall.co/call/bermuda) | +1 | No trunk prefix: dial the number exactly as written. | `+1 441 370 1234` |
| [Bhutan](https://internationalcall.co/call/bhutan) | +975 | No trunk prefix: dial the number exactly as written. | `+975 17 12 34 56` |
| [Bolivia](https://internationalcall.co/call/bolivia) | +591 | No trunk prefix: dial the number exactly as written. | `+591 71234567` |
| [Bosnia and Herzegovina](https://internationalcall.co/call/bosnia-and-herzegovina) | +387 | Drop the leading 0 when calling from abroad. | `+387 61 123 456` |
| [Botswana](https://internationalcall.co/call/botswana) | +267 | No trunk prefix: dial the number exactly as written. | `+267 71 123 456` |
| [Brazil](https://internationalcall.co/call/brazil) | +55 | No trunk prefix: dial the number exactly as written. | `+55 11 96123 4567` |
| British Indian Ocean Territory | +246 | No trunk prefix: dial the number exactly as written. | `+246 380 1234` |
| [British Virgin Islands](https://internationalcall.co/call/british-virgin-islands) | +1 | No trunk prefix: dial the number exactly as written. | `+1 284 300 1234` |
| [Brunei](https://internationalcall.co/call/brunei) | +673 | No trunk prefix: dial the number exactly as written. | `+673 712 3456` |
| [Bulgaria](https://internationalcall.co/call/bulgaria) | +359 | Drop the leading 0 when calling from abroad. | `+359 43 012 345` |
| Burkina Faso | +226 | No trunk prefix: dial the number exactly as written. | `+226 70 12 34 56` |
| Burundi | +257 | No trunk prefix: dial the number exactly as written. | `+257 79 56 12 34` |
| [Cambodia](https://internationalcall.co/call/cambodia) | +855 | Drop the leading 0 when calling from abroad. | `+855 91 234 567` |
| [Cameroon](https://internationalcall.co/call/cameroon) | +237 | No trunk prefix: dial the number exactly as written. | `+237 6 71 23 45 67` |
| [Canada](https://internationalcall.co/call/canada) | +1 | No trunk prefix: dial the number exactly as written. | `+1 506 234 5678` |
| [Cape Verde](https://internationalcall.co/call/cape-verde) | +238 | No trunk prefix: dial the number exactly as written. | `+238 991 12 34` |
| Caribbean Netherlands | +599 | No trunk prefix: dial the number exactly as written. | `+599 318 1234` |
| [Cayman Islands](https://internationalcall.co/call/cayman-islands) | +1 | No trunk prefix: dial the number exactly as written. | `+1 345 323 1234` |
| Central African Republic | +236 | No trunk prefix: dial the number exactly as written. | `+236 70 01 23 45` |
| Chad | +235 | No trunk prefix: dial the number exactly as written. | `+235 63 01 23 45` |
| [Chile](https://internationalcall.co/call/chile) | +56 | No trunk prefix: dial the number exactly as written. | `+56 2 2123 4567` |
| China | +86 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+86 131 2345 6789` |
| Christmas Island | +61 | Drop the leading 0 when calling from abroad. | `+61 412 345 678` |
| Cocos (Keeling) Islands | +61 | Drop the leading 0 when calling from abroad. | `+61 412 345 678` |
| [Colombia](https://internationalcall.co/call/colombia) | +57 | No trunk prefix: dial the number exactly as written. | `+57 321 1234567` |
| Comoros | +269 | No trunk prefix: dial the number exactly as written. | `+269 321 23 45` |
| Congo - Brazzaville | +242 | No trunk prefix: dial the number exactly as written. | `+242 06 123 4567` |
| Congo - Kinshasa | +243 | Drop the leading 0 when calling from abroad. | `+243 991 234 567` |
| Cook Islands | +682 | No trunk prefix: dial the number exactly as written. | `+682 71 234` |
| [Costa Rica](https://internationalcall.co/call/costa-rica) | +506 | No trunk prefix: dial the number exactly as written. | `+506 8312 3456` |
| [Côte d’Ivoire](https://internationalcall.co/call/cote-d-ivoire) | +225 | No trunk prefix: dial the number exactly as written. | `+225 01 23 45 6789` |
| [Croatia](https://internationalcall.co/call/croatia) | +385 | Drop the leading 0 when calling from abroad. | `+385 92 123 4567` |
| Curaçao | +599 | No trunk prefix: dial the number exactly as written. | `+599 9 518 1234` |
| [Cyprus](https://internationalcall.co/call/cyprus) | +357 | No trunk prefix: dial the number exactly as written. | `+357 96 123456` |
| [Czechia](https://internationalcall.co/call/czechia) | +420 | No trunk prefix: dial the number exactly as written. | `+420 601 123 456` |
| [Denmark](https://internationalcall.co/call/denmark) | +45 | No trunk prefix: dial the number exactly as written. | `+45 34 41 23 45` |
| [Djibouti](https://internationalcall.co/call/djibouti) | +253 | No trunk prefix: dial the number exactly as written. | `+253 77 83 10 01` |
| [Dominica](https://internationalcall.co/call/dominica) | +1 | No trunk prefix: dial the number exactly as written. | `+1 767 225 1234` |
| [Dominican Republic](https://internationalcall.co/call/dominican-republic) | +1 | No trunk prefix: dial the number exactly as written. | `+1 809 234 5678` |
| [Ecuador](https://internationalcall.co/call/ecuador) | +593 | Drop the leading 0 when calling from abroad. | `+593 99 123 4567` |
| [Egypt](https://internationalcall.co/call/egypt) | +20 | Drop the leading 0 when calling from abroad. | `+20 10 01234567` |
| [El Salvador](https://internationalcall.co/call/el-salvador) | +503 | No trunk prefix: dial the number exactly as written. | `+503 7012 3456` |
| Equatorial Guinea | +240 | No trunk prefix: dial the number exactly as written. | `+240 222 123 456` |
| [Eritrea](https://internationalcall.co/call/eritrea) | +291 | Drop the leading 0 when calling from abroad. | `+291 7 123 456` |
| Estonia | +372 | No trunk prefix: dial the number exactly as written. | `+372 5123 4567` |
| [Eswatini](https://internationalcall.co/call/eswatini) | +268 | No trunk prefix: dial the number exactly as written. | `+268 7612 3456` |
| [Ethiopia](https://internationalcall.co/call/ethiopia) | +251 | Drop the leading 0 when calling from abroad. | `+251 91 123 4567` |
| Falkland Islands | +500 | No trunk prefix: dial the number exactly as written. | `+500 51234` |
| [Faroe Islands](https://internationalcall.co/call/faroe-islands) | +298 | No trunk prefix: dial the number exactly as written. | `+298 21 12 34` |
| [Fiji](https://internationalcall.co/call/fiji) | +679 | No trunk prefix: dial the number exactly as written. | `+679 701 2345` |
| [Finland](https://internationalcall.co/call/finland) | +358 | Drop the leading 0 when calling from abroad. | `+358 41 2345678` |
| [France](https://internationalcall.co/call/france) | +33 | Drop the leading 0 when calling from abroad. | `+33 6 12 34 56 78` |
| [French Guiana](https://internationalcall.co/call/french-guiana) | +594 | Drop the leading 0 when calling from abroad. | `+594 694 20 12 34` |
| [French Polynesia](https://internationalcall.co/call/french-polynesia) | +689 | No trunk prefix: dial the number exactly as written. | `+689 87 12 34 56` |
| Gabon | +241 | No trunk prefix: dial the number exactly as written. | `+241 06 03 12 34` |
| Gambia | +220 | No trunk prefix: dial the number exactly as written. | `+220 301 2345` |
| [Georgia](https://internationalcall.co/call/georgia) | +995 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+995 555 12 34 56` |
| [Germany](https://internationalcall.co/call/germany) | +49 | Drop the leading 0 when calling from abroad. | `+49 1512 3456789` |
| [Ghana](https://internationalcall.co/call/ghana) | +233 | Drop the leading 0 when calling from abroad. | `+233 23 123 4567` |
| [Gibraltar](https://internationalcall.co/call/gibraltar) | +350 | No trunk prefix: dial the number exactly as written. | `+350 57123456` |
| [Greece](https://internationalcall.co/call/greece) | +30 | No trunk prefix: dial the number exactly as written. | `+30 691 234 5678` |
| [Greenland](https://internationalcall.co/call/greenland) | +299 | No trunk prefix: dial the number exactly as written. | `+299 22 12 34` |
| [Grenada](https://internationalcall.co/call/grenada) | +1 | No trunk prefix: dial the number exactly as written. | `+1 473 403 1234` |
| [Guadeloupe](https://internationalcall.co/call/guadeloupe) | +590 | Drop the leading 0 when calling from abroad. | `+590 690 00 12 34` |
| [Guam](https://internationalcall.co/call/guam) | +1 | No trunk prefix: dial the number exactly as written. | `+1 671 300 1234` |
| [Guatemala](https://internationalcall.co/call/guatemala) | +502 | No trunk prefix: dial the number exactly as written. | `+502 5123 4567` |
| [Guernsey](https://internationalcall.co/call/guernsey) | +44 | Drop the leading 0 when calling from abroad. | `+44 7781 123456` |
| Guinea | +224 | No trunk prefix: dial the number exactly as written. | `+224 601 12 34 56` |
| Guinea-Bissau | +245 | No trunk prefix: dial the number exactly as written. | `+245 955 012 345` |
| [Guyana](https://internationalcall.co/call/guyana) | +592 | No trunk prefix: dial the number exactly as written. | `+592 609 1234` |
| [Haiti](https://internationalcall.co/call/haiti) | +509 | No trunk prefix: dial the number exactly as written. | `+509 34 10 1234` |
| [Honduras](https://internationalcall.co/call/honduras) | +504 | No trunk prefix: dial the number exactly as written. | `+504 9123 4567` |
| [Hong Kong](https://internationalcall.co/call/hong-kong) | +852 | No trunk prefix: dial the number exactly as written. | `+852 5123 4567` |
| [Hungary](https://internationalcall.co/call/hungary) | +36 | Drop the leading 06 when calling from abroad. | `+36 20 123 4567` |
| [Iceland](https://internationalcall.co/call/iceland) | +354 | No trunk prefix: dial the number exactly as written. | `+354 611 1234` |
| [India](https://internationalcall.co/call/india) | +91 | Drop the leading 0 when calling from abroad. | `+91 81234 56789` |
| [Indonesia](https://internationalcall.co/call/indonesia) | +62 | Drop the leading 0 when calling from abroad. | `+62 812 345 678` |
| [Iraq](https://internationalcall.co/call/iraq) | +964 | Drop the leading 0 when calling from abroad. | `+964 791 234 5678` |
| [Ireland](https://internationalcall.co/call/ireland) | +353 | Drop the leading 0 when calling from abroad. | `+353 85 012 3456` |
| [Isle of Man](https://internationalcall.co/call/isle-of-man) | +44 | Drop the leading 0 when calling from abroad. | `+44 7924 123456` |
| [Israel](https://internationalcall.co/call/israel) | +972 | Drop the leading 0 when calling from abroad. | `+972 50 234 5678` |
| [Italy](https://internationalcall.co/call/italy) | +39 | No trunk prefix: dial the number exactly as written. | `+39 312 345 6789` |
| [Jamaica](https://internationalcall.co/call/jamaica) | +1 | No trunk prefix: dial the number exactly as written. | `+1 876 210 1234` |
| [Japan](https://internationalcall.co/call/japan) | +81 | Drop the leading 0 when calling from abroad. | `+81 90 1234 5678` |
| [Jersey](https://internationalcall.co/call/jersey) | +44 | Drop the leading 0 when calling from abroad. | `+44 7797 712345` |
| [Jordan](https://internationalcall.co/call/jordan) | +962 | Drop the leading 0 when calling from abroad. | `+962 7 9012 3456` |
| [Kazakhstan](https://internationalcall.co/call/kazakhstan) | +7 | Drop the leading 8 when calling from abroad. | `+7 771 000 9998` |
| [Kenya](https://internationalcall.co/call/kenya) | +254 | Drop the leading 0 when calling from abroad. | `+254 712 123456` |
| Kiribati | +686 | No trunk prefix: dial the number exactly as written. | `+686 72001234` |
| Kosovo | +383 | Drop the leading 0 when calling from abroad. | `+383 43 201 234` |
| [Kuwait](https://internationalcall.co/call/kuwait) | +965 | No trunk prefix: dial the number exactly as written. | `+965 500 12345` |
| [Kyrgyzstan](https://internationalcall.co/call/kyrgyzstan) | +996 | Drop the leading 0 when calling from abroad. | `+996 700 123 456` |
| Laos | +856 | Drop the leading 0 when calling from abroad. | `+856 20 23 123 456` |
| Latvia | +371 | No trunk prefix: dial the number exactly as written. | `+371 21 234 567` |
| [Lebanon](https://internationalcall.co/call/lebanon) | +961 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+961 71 123 456` |
| [Lesotho](https://internationalcall.co/call/lesotho) | +266 | No trunk prefix: dial the number exactly as written. | `+266 5012 3456` |
| [Liberia](https://internationalcall.co/call/liberia) | +231 | Drop the leading 0 when calling from abroad. | `+231 77 012 3456` |
| [Libya](https://internationalcall.co/call/libya) | +218 | Drop the leading 0 when calling from abroad. | `+218 91 2345678` |
| [Liechtenstein](https://internationalcall.co/call/liechtenstein) | +423 | No trunk prefix: dial the number exactly as written. | `+423 660 234 567` |
| Lithuania | +370 | Drop the leading 0 when calling from abroad. | `+370 612 34567` |
| [Luxembourg](https://internationalcall.co/call/luxembourg) | +352 | No trunk prefix: dial the number exactly as written. | `+352 628 123 456` |
| [Macau](https://internationalcall.co/call/macau) | +853 | No trunk prefix: dial the number exactly as written. | `+853 6612 3456` |
| Madagascar | +261 | Drop the leading 0 when calling from abroad. | `+261 32 12 345 67` |
| Malawi | +265 | Drop the leading 0 when calling from abroad. | `+265 991 23 45 67` |
| [Malaysia](https://internationalcall.co/call/malaysia) | +60 | Drop the leading 0 when calling from abroad. | `+60 12 345 6789` |
| Maldives | +960 | No trunk prefix: dial the number exactly as written. | `+960 771 2345` |
| [Mali](https://internationalcall.co/call/mali) | +223 | No trunk prefix: dial the number exactly as written. | `+223 65 01 23 45` |
| [Malta](https://internationalcall.co/call/malta) | +356 | No trunk prefix: dial the number exactly as written. | `+356 9696 1234` |
| [Marshall Islands](https://internationalcall.co/call/marshall-islands) | +692 | No trunk prefix: dial the number exactly as written. | `+692 235 1234` |
| [Martinique](https://internationalcall.co/call/martinique) | +596 | Drop the leading 0 when calling from abroad. | `+596 696 20 12 34` |
| Mauritania | +222 | No trunk prefix: dial the number exactly as written. | `+222 22 12 34 56` |
| [Mauritius](https://internationalcall.co/call/mauritius) | +230 | No trunk prefix: dial the number exactly as written. | `+230 5251 2345` |
| [Mayotte](https://internationalcall.co/call/mayotte) | +262 | Drop the leading 0 when calling from abroad. | `+262 639 01 23 45` |
| [Mexico](https://internationalcall.co/call/mexico) | +52 | No trunk prefix: dial the number exactly as written. | `+52 222 123 4567` |
| Micronesia | +691 | No trunk prefix: dial the number exactly as written. | `+691 350 1234` |
| [Moldova](https://internationalcall.co/call/moldova) | +373 | Drop the leading 0 when calling from abroad. | `+373 621 12 345` |
| Monaco | +377 | Drop the leading 0 when calling from abroad. | `+377 6 12 34 56 78` |
| [Mongolia](https://internationalcall.co/call/mongolia) | +976 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+976 8812 3456` |
| [Montenegro](https://internationalcall.co/call/montenegro) | +382 | Drop the leading 0 when calling from abroad. | `+382 60 123 456` |
| Montserrat | +1 | No trunk prefix: dial the number exactly as written. | `+1 664 492 3456` |
| [Morocco](https://internationalcall.co/call/morocco) | +212 | Drop the leading 0 when calling from abroad. | `+212 6 50 12 34 56` |
| [Mozambique](https://internationalcall.co/call/mozambique) | +258 | No trunk prefix: dial the number exactly as written. | `+258 82 123 4567` |
| [Myanmar](https://internationalcall.co/call/myanmar) | +95 | Drop the leading 0 when calling from abroad. | `+95 9 212 3456` |
| [Namibia](https://internationalcall.co/call/namibia) | +264 | Drop the leading 0 when calling from abroad. | `+264 81 123 4567` |
| Nauru | +674 | No trunk prefix: dial the number exactly as written. | `+674 555 1234` |
| [Nepal](https://internationalcall.co/call/nepal) | +977 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+977 984 1234567` |
| [Netherlands](https://internationalcall.co/call/netherlands) | +31 | Drop the leading 0 when calling from abroad. | `+31 6 12345678` |
| [New Caledonia](https://internationalcall.co/call/new-caledonia) | +687 | No trunk prefix: dial the number exactly as written. | `+687 75 12 34` |
| [New Zealand](https://internationalcall.co/call/new-zealand) | +64 | Drop the leading 0 when calling from abroad. | `+64 21 123 4567` |
| [Nicaragua](https://internationalcall.co/call/nicaragua) | +505 | No trunk prefix: dial the number exactly as written. | `+505 8123 4567` |
| Niger | +227 | No trunk prefix: dial the number exactly as written. | `+227 93 12 34 56` |
| [Nigeria](https://internationalcall.co/call/nigeria) | +234 | Drop the leading 0 when calling from abroad. | `+234 802 123 4567` |
| Niue | +683 | No trunk prefix: dial the number exactly as written. | `+683 888 4012` |
| Norfolk Island | +672 | No trunk prefix: dial the number exactly as written. | `+672 3 81234` |
| [North Macedonia](https://internationalcall.co/call/north-macedonia) | +389 | Drop the leading 0 when calling from abroad. | `+389 72 345 678` |
| [Northern Mariana Islands](https://internationalcall.co/call/northern-mariana-islands) | +1 | No trunk prefix: dial the number exactly as written. | `+1 670 234 5678` |
| [Norway](https://internationalcall.co/call/norway) | +47 | No trunk prefix: dial the number exactly as written. | `+47 406 12 345` |
| [Oman](https://internationalcall.co/call/oman) | +968 | No trunk prefix: dial the number exactly as written. | `+968 9212 3456` |
| [Pakistan](https://internationalcall.co/call/pakistan) | +92 | Drop the leading 0 when calling from abroad. | `+92 301 2345678` |
| [Palau](https://internationalcall.co/call/palau) | +680 | No trunk prefix: dial the number exactly as written. | `+680 620 1234` |
| [Palestine](https://internationalcall.co/call/palestine) | +970 | Drop the leading 0 when calling from abroad. | `+970 599 123 456` |
| [Panama](https://internationalcall.co/call/panama) | +507 | No trunk prefix: dial the number exactly as written. | `+507 6123 4567` |
| Papua New Guinea | +675 | No trunk prefix: dial the number exactly as written. | `+675 7012 3456` |
| [Paraguay](https://internationalcall.co/call/paraguay) | +595 | Drop the leading 0 when calling from abroad. | `+595 961 456789` |
| [Peru](https://internationalcall.co/call/peru) | +51 | Drop a leading 0 only if the number has one (landlines often do, mobiles may not). | `+51 912 345 678` |
| [Philippines](https://internationalcall.co/call/philippines) | +63 | Drop the leading 0 when calling from abroad. | `+63 905 123 4567` |
| [Poland](https://internationalcall.co/call/poland) | +48 | No trunk prefix: dial the number exactly as written. | `+48 512 345 678` |
| [Portugal](https://internationalcall.co/call/portugal) | +351 | No trunk prefix: dial the number exactly as written. | `+351 912 345 678` |
| [Puerto Rico](https://internationalcall.co/call/puerto-rico) | +1 | No trunk prefix: dial the number exactly as written. | `+1 787 234 5678` |
| [Qatar](https://internationalcall.co/call/qatar) | +974 | No trunk prefix: dial the number exactly as written. | `+974 3312 3456` |
| [Réunion](https://internationalcall.co/call/reunion) | +262 | Drop the leading 0 when calling from abroad. | `+262 692 12 34 56` |
| [Romania](https://internationalcall.co/call/romania) | +40 | Drop the leading 0 when calling from abroad. | `+40 712 034 567` |
| [Russia](https://internationalcall.co/call/russia) | +7 | Drop the leading 8 when calling from abroad. | `+7 912 345 67 89` |
| [Rwanda](https://internationalcall.co/call/rwanda) | +250 | Drop the leading 0 when calling from abroad. | `+250 720 123 456` |
| [Saint Kitts and Nevis](https://internationalcall.co/call/saint-kitts-and-nevis) | +1 | No trunk prefix: dial the number exactly as written. | `+1 869 765 2917` |
| [Saint Lucia](https://internationalcall.co/call/saint-lucia) | +1 | No trunk prefix: dial the number exactly as written. | `+1 758 284 5678` |
| [Saint Vincent and the Grenadines](https://internationalcall.co/call/saint-vincent-and-the-grenadines) | +1 | No trunk prefix: dial the number exactly as written. | `+1 784 430 1234` |
| Samoa | +685 | No trunk prefix: dial the number exactly as written. | `+685 72 12345` |
| [San Marino](https://internationalcall.co/call/san-marino) | +378 | No trunk prefix: dial the number exactly as written. | `+378 66 66 12 12` |
| São Tomé & Príncipe | +239 | No trunk prefix: dial the number exactly as written. | `+239 981 2345` |
| [Saudi Arabia](https://internationalcall.co/call/saudi-arabia) | +966 | Drop the leading 0 when calling from abroad. | `+966 51 234 5678` |
| [Senegal](https://internationalcall.co/call/senegal) | +221 | No trunk prefix: dial the number exactly as written. | `+221 70 123 45 67` |
| Serbia | +381 | Drop the leading 0 when calling from abroad. | `+381 60 1234567` |
| Seychelles | +248 | No trunk prefix: dial the number exactly as written. | `+248 2 510 123` |
| Sierra Leone | +232 | Drop the leading 0 when calling from abroad. | `+232 25 123456` |
| [Singapore](https://internationalcall.co/call/singapore) | +65 | No trunk prefix: dial the number exactly as written. | `+65 8123 4567` |
| [Sint Maarten](https://internationalcall.co/call/sint-maarten) | +1 | No trunk prefix: dial the number exactly as written. | `+1 721 520 5678` |
| [Slovakia](https://internationalcall.co/call/slovakia) | +421 | Drop the leading 0 when calling from abroad. | `+421 912 123 456` |
| [Slovenia](https://internationalcall.co/call/slovenia) | +386 | Drop the leading 0 when calling from abroad. | `+386 31 234 567` |
| Solomon Islands | +677 | No trunk prefix: dial the number exactly as written. | `+677 74 21234` |
| Somalia | +252 | No trunk prefix: dial the number exactly as written. | `+252 7 1123456` |
| [South Africa](https://internationalcall.co/call/south-africa) | +27 | Drop the leading 0 when calling from abroad. | `+27 71 123 4567` |
| [South Korea](https://internationalcall.co/call/south-korea) | +82 | Drop the leading 0 when calling from abroad. | `+82 10 2000 0000` |
| [South Sudan](https://internationalcall.co/call/south-sudan) | +211 | Drop the leading 0 when calling from abroad. | `+211 977 123 456` |
| [Spain](https://internationalcall.co/call/spain) | +34 | No trunk prefix: dial the number exactly as written. | `+34 612 34 56 78` |
| [Sri Lanka](https://internationalcall.co/call/sri-lanka) | +94 | Drop the leading 0 when calling from abroad. | `+94 71 234 5678` |
| St. Barthélemy | +590 | Drop the leading 0 when calling from abroad. | `+590 690 00 12 34` |
| St. Helena | +290 | No trunk prefix: dial the number exactly as written. | `+290 51234` |
| St. Martin | +590 | Drop the leading 0 when calling from abroad. | `+590 690 00 12 34` |
| St. Pierre & Miquelon | +508 | Drop the leading 0 when calling from abroad. | `+508 55 12 34` |
| [Sudan](https://internationalcall.co/call/sudan) | +249 | Drop the leading 0 when calling from abroad. | `+249 91 123 1234` |
| [Suriname](https://internationalcall.co/call/suriname) | +597 | No trunk prefix: dial the number exactly as written. | `+597 741 2345` |
| Svalbard & Jan Mayen | +47 | No trunk prefix: dial the number exactly as written. | `+47 412 34 567` |
| [Sweden](https://internationalcall.co/call/sweden) | +46 | Drop the leading 0 when calling from abroad. | `+46 70 123 45 67` |
| [Switzerland](https://internationalcall.co/call/switzerland) | +41 | Drop the leading 0 when calling from abroad. | `+41 78 123 45 67` |
| [Taiwan](https://internationalcall.co/call/taiwan) | +886 | Drop the leading 0 when calling from abroad. | `+886 912 345 678` |
| [Tajikistan](https://internationalcall.co/call/tajikistan) | +992 | No trunk prefix: dial the number exactly as written. | `+992 91 712 3456` |
| [Tanzania](https://internationalcall.co/call/tanzania) | +255 | Drop the leading 0 when calling from abroad. | `+255 621 234 567` |
| [Thailand](https://internationalcall.co/call/thailand) | +66 | Drop the leading 0 when calling from abroad. | `+66 81 234 5678` |
| [Timor-Leste](https://internationalcall.co/call/timor-leste) | +670 | No trunk prefix: dial the number exactly as written. | `+670 7721 2345` |
| [Togo](https://internationalcall.co/call/togo) | +228 | No trunk prefix: dial the number exactly as written. | `+228 90 11 23 45` |
| Tokelau | +690 | No trunk prefix: dial the number exactly as written. | `+690 7290` |
| Tonga | +676 | No trunk prefix: dial the number exactly as written. | `+676 771 5123` |
| [Trinidad and Tobago](https://internationalcall.co/call/trinidad-and-tobago) | +1 | No trunk prefix: dial the number exactly as written. | `+1 868 291 1234` |
| Tristan da Cunha | +290 | No trunk prefix: dial the number exactly as written. | `+290 8999` |
| Tunisia | +216 | No trunk prefix: dial the number exactly as written. | `+216 20 123 456` |
| [Turkey](https://internationalcall.co/call/turkey) | +90 | Drop the leading 0 when calling from abroad. | `+90 501 234 56 78` |
| Turkmenistan | +993 | Drop the leading 8 when calling from abroad. | `+993 66 123456` |
| [Turks and Caicos Islands](https://internationalcall.co/call/turks-and-caicos-islands) | +1 | No trunk prefix: dial the number exactly as written. | `+1 649 231 1234` |
| Tuvalu | +688 | No trunk prefix: dial the number exactly as written. | `+688 90 1234` |
| [Uganda](https://internationalcall.co/call/uganda) | +256 | Drop the leading 0 when calling from abroad. | `+256 712 345678` |
| [Ukraine](https://internationalcall.co/call/ukraine) | +380 | Drop the leading 0 when calling from abroad. | `+380 50 123 4567` |
| [United Arab Emirates](https://internationalcall.co/call/united-arab-emirates) | +971 | Drop the leading 0 when calling from abroad. | `+971 50 123 4567` |
| [United Kingdom](https://internationalcall.co/call/united-kingdom) | +44 | Drop the leading 0 when calling from abroad. | `+44 7400 123456` |
| [United States](https://internationalcall.co/call/united-states) | +1 | No trunk prefix: dial the number exactly as written. | `+1 201 555 0123` |
| [Uruguay](https://internationalcall.co/call/uruguay) | +598 | Drop the leading 0 when calling from abroad. | `+598 94 231 234` |
| [US Virgin Islands](https://internationalcall.co/call/us-virgin-islands) | +1 | No trunk prefix: dial the number exactly as written. | `+1 340 642 1234` |
| [Uzbekistan](https://internationalcall.co/call/uzbekistan) | +998 | No trunk prefix: dial the number exactly as written. | `+998 91 234 56 78` |
| Vanuatu | +678 | No trunk prefix: dial the number exactly as written. | `+678 591 2345` |
| Vatican City | +39 | No trunk prefix: dial the number exactly as written. | `+39 312 345 6789` |
| [Venezuela](https://internationalcall.co/call/venezuela) | +58 | Drop the leading 0 when calling from abroad. | `+58 412 1234567` |
| [Vietnam](https://internationalcall.co/call/vietnam) | +84 | Drop the leading 0 when calling from abroad. | `+84 912 345 678` |
| Wallis & Futuna | +681 | No trunk prefix: dial the number exactly as written. | `+681 82 12 34` |
| Western Sahara | +212 | Drop the leading 0 when calling from abroad. | `+212 6 50 12 34 56` |
| [Yemen](https://internationalcall.co/call/yemen) | +967 | Drop the leading 0 when calling from abroad. | `+967 712 345 678` |
| Zambia | +260 | Drop the leading 0 when calling from abroad. | `+260 95 5123456` |
| Zimbabwe | +263 | Drop the leading 0 when calling from abroad. | `+263 71 234 5678` |
## Live REST API, Embeddable Widget, Browser Extension & MCP Server

- **Free REST API & OpenAPI 3.1 (CORS enabled, no API key)**: [internationalcall.co/docs/api](https://internationalcall.co/docs/api) (`/api/v1/lookup`, `/api/v1/dialing`, `/api/v1/rates`, `/openapi.json`)
- **Remote MCP Server for AI Assistants**: `https://internationalcall.co/api/mcp` ([founden-bot/internationalcall-mcp](https://github.com/founden-bot/internationalcall-mcp))
- **Embeddable Directory Widget for Publishers (CC BY 4.0)**: [internationalcall.co/embed](https://internationalcall.co/embed)
- **Click-to-Call Browser Extension (Chrome, Edge, Firefox)**: [internationalcall.co/extension](https://internationalcall.co/extension) ([founden-bot/internationalcall-browser-extension](https://github.com/founden-bot/internationalcall-browser-extension))
- **Data-Only Travel eSIM Calling Guide & Calculator**: [internationalcall.co/call/make-calls-with-data-only-esim](https://internationalcall.co/call/make-calls-with-data-only-esim) ([Hugging Face Space](https://huggingface.co/spaces/internationalcall/data-only-esim-call-calculator))

### Interactive Tools & Overseas Guides

- [Toll-Free Number Lookup From Abroad (1-800, 0800, 1300) on Hugging Face](https://huggingface.co/spaces/internationalcall/toll-free-abroad-lookup)
- [Live Agency Calling Hours Checker (IRS, USCIS, HMRC, DWP, CRA, ATO) on Hugging Face](https://huggingface.co/spaces/internationalcall/international-call-time-checker)
- [Call any landline or mobile over Wi-Fi (no SIM card)](https://internationalcall.co/call/call-landline-over-wifi)
- [Make regular phone calls with a data-only travel eSIM](https://internationalcall.co/call/make-calls-with-data-only-esim)


## Live International Calling Rates CSV (CC BY 4.0)

- [international-calling-rates.csv](./international-calling-rates.csv): Live per-minute landline and mobile calling rates across 167 destinations from [InternationalCall.co](https://internationalcall.co/pricing) (CC BY 4.0).
- Full AI-assistant reference: https://internationalcall.co/llms-full.txt
- Public MCP server (dialing rules, live rates, overseas bank/airline/embassy numbers, toll-free checker): https://internationalcall.co/api/mcp

## Holiday & Winter 2026-2027 Calling Hubs

- [Call Home for Christmas 2026 (live landline & mobile rates)](https://internationalcall.co/call/christmas-calls-abroad)
- [Call Home for New Year 2027 (midnight waves & live rates)](https://internationalcall.co/call/new-year-calls-abroad)
- [Holiday Calling Times & Office Closures (93 countries)](https://internationalcall.co/call/holidays)
- [Airlines from Abroad](https://internationalcall.co/call/airlines-from-abroad) ([Air Canada](https://internationalcall.co/call/air-canada-from-abroad), [Turkish Airlines](https://internationalcall.co/call/turkish-airlines-from-abroad), [Delta](https://internationalcall.co/call/delta-from-abroad), [United](https://internationalcall.co/call/united-airlines-from-abroad), [British Airways](https://internationalcall.co/call/british-airways-from-abroad))
- [Banks & Blocked Cards Abroad](https://internationalcall.co/call/lost-card-abroad) ([Navy Federal Credit Union](https://internationalcall.co/call/navy-federal-from-abroad), [Chase](https://internationalcall.co/call/chase-from-abroad), [Amex](https://internationalcall.co/call/amex-from-abroad))

## Peak Dec 18 to Jan 2 Holiday Diaspora & Airline Corridors (Updated Dec 17, 2026)

- **31 Dedicated Holiday Airline Disruption Hubs:** https://internationalcall.co/call/flight-cancelled-abroad & https://internationalcall.co/call/airlines-from-abroad (Delta, United, American, Southwest, JetBlue, Alaska, Air Canada, WestJet, British Airways, Virgin Atlantic, easyJet, Ryanair, Aer Lingus, Lufthansa, Air France, KLM, Iberia, TAP Air Portugal, ITA Airways, LOT Polish Airlines, Finnair, Turkish Airlines, Emirates, Qatar Airways, Qantas, Air New Zealand, Singapore Airlines, ANA & JAL, Korean Air & Asiana, LATAM, Philippine Airlines)
- **24/7 Consular & Embassy Emergency Lines:** https://internationalcall.co/call/consular-help-abroad
- **Expanded Diaspora Corridor Guides (49 destination families, 2,857 bidirectional routes):** Added [Georgia](https://internationalcall.co/call/georgia/from/germany), [Lebanon](https://internationalcall.co/call/lebanon/from/france), [Saudi Arabia](https://internationalcall.co/call/saudi-arabia/from/united-kingdom), [Egypt](https://internationalcall.co/call/egypt/from/germany), [Pakistan](https://internationalcall.co/call/pakistan/from/united-kingdom), [Colombia](https://internationalcall.co/call/colombia/from/spain), [Malaysia](https://internationalcall.co/call/malaysia/from/united-kingdom), [Indonesia](https://internationalcall.co/call/indonesia/from/united-kingdom), [Greece](https://internationalcall.co/call/greece/from/germany), [Israel](https://internationalcall.co/call/israel/from/united-kingdom), [Ghana](https://internationalcall.co/call/ghana/from/united-kingdom), [Kenya](https://internationalcall.co/call/kenya/from/united-kingdom), [Ecuador](https://internationalcall.co/call/ecuador/from/spain), [Armenia](https://internationalcall.co/call/armenia/from/france), and [Taiwan](https://internationalcall.co/call/taiwan/from/canada).
- **MCP Server v2.0.0 (Streamable HTTP, no key required, optional OAuth 2.1 for Claude, Mistral, Cursor, ChatGPT):** `https://internationalcall.co/api/mcp` (`prepare_call`, `get_dialing_instructions`, `find_number_for_callers_abroad`, `check_toll_free_from_abroad`, `get_call_price`, `find_bank_and_gov_hotline_hub`)
- **January 2027 Bank, Tax Office, Embassy & Airline Reopening Hubs (10 languages):** https://internationalcall.co/call/january-bank-embassy-tax-calls (also [airlines](https://internationalcall.co/call/airlines-from-abroad), [US 1-800 from abroad](https://internationalcall.co/call/toll-free-from-abroad), [ES](https://internationalcall.co/es/llamar/bancos-impuestos-aerolineas-enero), [FR](https://internationalcall.co/fr/appeler-banques-impots-aeriennes-janvier), [DE](https://internationalcall.co/de/banken-finanzamt-fluggesellschaften-januar), [PT](https://internationalcall.co/pt/ligar/bancos-impostos-companhias-aereas-janeiro), [JA](https://internationalcall.co/ja/kaigai-ginko-zeimu-koku-january), [KO](https://internationalcall.co/ko/haeoe-eunhaeng-segeum-hanggong-january))
- **Android App (Google Play, 83-locale prepaid credit packs, 12-month validity):** https://play.google.com/store/apps/details?id=co.internationalcall.app
- **iPhone & iPad App (App Store, 50 store locales):** https://apps.apple.com/app/id6841345946 ([Banks, Embassies & US 1-800](https://apps.apple.com/us/app/international-call-call-abroad/id6841345946?ppid=6a031614-efbd-4bc2-ae89-a02f2cfbc558) | [Holiday Calls Over Wi-Fi & eSIM](https://apps.apple.com/us/app/international-call-call-abroad/id6841345946?ppid=0e5d5e5d-e4f3-4711-be8e-6f81855395f0))
- **iPhone App Store & Safari Dialer:** https://internationalcall.co/skype-alternative/iphone (App Store ID `6841345946`)
