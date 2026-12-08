#NBA Player Clustering

-Podatke smo uzeli iz biblioteke nba_api, LeagueDashPlayerStats (Base, Advanced statistike) i LeagueDashPlayerShotLocations(podaci o zonama suta)

-Sada cu ukratko objasniti kolone:
- PLAYER_ID - jedinstveni ID igraca
- PLAYER_NAME - ime i prezime igraca
- Age - godine igraca na pocetku sezone
- GP - Games played, broj odigranih utakmica
- MIN - minutes PER GAME, prosecno minuta po utakmici (u NBA utakmica traje 48min)
- MIN_TOTAL - Ukupno minuta u sezoni(GP*MIN)
- USG_PCT - procenat napada tima koji taj igrač završi (šutem, bacanjima, izgubljenom loptom) dok je na terenu
- AST_PCT - procenat koseva saigraca koje je on asistirao dok je na terenu(broj koseva saigraca koje je on asistirao/broj postignutih koseva saigraca)
- OREB_PCT - procenat uhvacenih lopti igraca u napadu kada njegov tim promasi
- DREB_PCT - procenat uhvacenih lopti igraca u odbrani kada protivnicki tim promasi
- TM_TOV_PCT - koliki deo poseda koje igrač završi se završi izgubljenom loptom
- TS_PCT - efikasnost igraca iz svih pozicija, svih suteva
- STL - ukradene lopte na 100 poseda
- BLK - blokade na 100 poseda
- FTA - Free Throw Attempted, izvedena slobodna bacanja na 100 poseda
- FGA - Field Goals Attempted, sutevi iz igre (sve sem bacanja) na 100 poseda
- Za sledecih 5 imamo _FGA (ukupan broj pokusaja u sezoni iz te zone) i _SHARE(udeo iz te zone u odnosu na sve suteve)
- Restricted_Area - zona ispod samog obruca(polaganja, zakucavanja)
- In_The_Paint_Non-RA - U reketu ali van polukruga(Restricted Area)
- Mid-Range - van reketa ali unutar linije za 3
- Corner_3 - Trojke iz oba kornera
- Above_the_Break_3 - trojka sa ostalog dela luka
- FTr - Free Throw Rate, odnos slobodnih bacanja na ukupan broj suteva iz igre(FTA/FGA)

Ove tri kolone (TS_PCT, MIN, GP, AGE) nece ulaziti u model vec su to za bolje tumacenje

Indetifikacione kolone su PLAYER_ID i PLAYER_NAME