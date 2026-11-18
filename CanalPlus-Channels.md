# 📺 CANAL+ channel numbers

*For the [TV guide card](Card-TvGuide)'s links, Android TV only.* Each channel of the [TV guide](TV-Guide)'s **xmltvfr.fr** sources that CANAL+ carries, with its entity and its number in CANAL+'s live link: `https://www.canalplus.com/live/?channel=<number>`. On an Apple TV the CANAL+ app ignores the number: give the channel's page instead (`https://www.canalplus.com/chaines/<channel>/`).

- The entities are those Astrion makes from xmltvfr.fr's guides (read in `xmltv_fr.xml.gz`); its other files use the same ids.
- The numbers come from the public channel list of the [iptv-org EPG project](https://github.com/iptv-org/epg) (`canalplus.com`), checked on canalplus.com in November 2026 for TF1, France 2, France 3, CANAL+, France 5, M6, Arte, the CANAL+ channels and Action.
- A channel outside your subscription opens CANAL+'s offer, not the live channel. A guide channel CANAL+ doesn't carry isn't listed.

In the builder's text mode, copy a line's entity and link: `sensor.epg_m6_fr | M6 | https://www.canalplus.com/live/?channel=313`.

## Ready to paste

In the builder, *TV guide card › Edit the list as text*: copy the lines of your channels (or all of them) and paste them. Keep only the channels of your subscription and those your guide keeps (*Devices › TV guide*); a channel the guide doesn't keep shows nothing.

<details><summary>Every line (222)</summary>

```
sensor.epg_2mmonde_fr | 2M Maroc | https://www.canalplus.com/live/?channel=54
sensor.epg_6ter_fr | 6ter | https://www.canalplus.com/live/?channel=521
sensor.epg_8montblanc_fr | 8 Mont Blanc | https://www.canalplus.com/live/?channel=262
sensor.epg_ab1_fr | AB1 | https://www.canalplus.com/live/?channel=611
sensor.epg_action_fr | Action | https://www.canalplus.com/live/?channel=504
sensor.epg_animaux_fr | Animaux | https://www.canalplus.com/live/?channel=503
sensor.epg_arte_fr | Arte | https://www.canalplus.com/live/?channel=154
sensor.epg_astrocenter_fr | Astrocenter TV | https://www.canalplus.com/live/?channel=632
sensor.epg_abmoteurs_fr | Automoto la chaine | https://www.canalplus.com/live/?channel=612
sensor.epg_beinsports1_fr | beIN SPORTS 1 | https://www.canalplus.com/live/?channel=381
sensor.epg_beinsports2_fr | beIN SPORTS 2 | https://www.canalplus.com/live/?channel=384
sensor.epg_beinsports3_fr | beIN SPORTS 3 | https://www.canalplus.com/live/?channel=516
sensor.epg_beinsportsmax10_fr | beIN SPORTS MAX 10 | https://www.canalplus.com/live/?channel=605
sensor.epg_beinsportsmax4_fr | beIN SPORTS MAX 4 | https://www.canalplus.com/live/?channel=596
sensor.epg_beinsportsmax5_fr | beIN SPORTS MAX 5 | https://www.canalplus.com/live/?channel=597
sensor.epg_beinsportsmax6_fr | beIN SPORTS MAX 6 | https://www.canalplus.com/live/?channel=598
sensor.epg_beinsportsmax7_fr | beIN SPORTS MAX 7 | https://www.canalplus.com/live/?channel=599
sensor.epg_beinsportsmax8_fr | beIN SPORTS MAX 8 | https://www.canalplus.com/live/?channel=603
sensor.epg_beinsportsmax9_fr | beIN SPORTS MAX 9 | https://www.canalplus.com/live/?channel=604
sensor.epg_bfmbusiness_fr | BFM Business | https://www.canalplus.com/live/?channel=645
sensor.epg_bfmtv_fr | BFM TV | https://www.canalplus.com/live/?channel=633
sensor.epg_boomerang_fr | Boomerang | https://www.canalplus.com/live/?channel=530
sensor.epg_canalj_fr | CANAL J | https://www.canalplus.com/live/?channel=525
sensor.epg_canalplus_fr | Canal+ | https://www.canalplus.com/live/?channel=301
sensor.epg_canalplusboxoffice_fr | CANAL+ BOX OFFICE | https://www.canalplus.com/live/?channel=1074
sensor.epg_canalpluscinema_fr | Canal+ Cinema | https://www.canalplus.com/live/?channel=198
sensor.epg_canalplusdocs_fr | Canal+ Docs | https://www.canalplus.com/live/?channel=899
sensor.epg_canalplusfoot_fr | Canal+ Foot | https://www.canalplus.com/live/?channel=19
sensor.epg_canalplusgrandecran_fr | Canal+ Grand Ecran | https://www.canalplus.com/live/?channel=900
sensor.epg_canalpluskids_fr | Canal+ Kids | https://www.canalplus.com/live/?channel=259
sensor.epg_canalpluslive1_fr | Canal+ Live 1 | https://www.canalplus.com/live/?channel=1135
sensor.epg_canalpluslive10_fr | Canal+ Live 10 | https://www.canalplus.com/live/?channel=1144
sensor.epg_canalpluslive11_fr | Canal+ Live 11 | https://www.canalplus.com/live/?channel=1145
sensor.epg_canalpluslive12_fr | Canal+ Live 12 | https://www.canalplus.com/live/?channel=1146
sensor.epg_canalpluslive13_fr | Canal+ Live 13 | https://www.canalplus.com/live/?channel=1147
sensor.epg_canalpluslive14_fr | Canal+ Live 14 | https://www.canalplus.com/live/?channel=1148
sensor.epg_canalpluslive15_fr | Canal+ Live 15 | https://www.canalplus.com/live/?channel=1149
sensor.epg_canalpluslive16_fr | Canal+ Live 16 | https://www.canalplus.com/live/?channel=1150
sensor.epg_canalpluslive17_fr | Canal+ Live 17 | https://www.canalplus.com/live/?channel=1151
sensor.epg_canalpluslive18_fr | Canal+ Live 18 | https://www.canalplus.com/live/?channel=1152
sensor.epg_canalpluslive19_fr | Canal+ Live 19 | https://www.canalplus.com/live/?channel=1153
sensor.epg_canalpluslive2_fr | Canal+ Live 2 | https://www.canalplus.com/live/?channel=1136
sensor.epg_canalpluslive3_fr | Canal+ Live 3 | https://www.canalplus.com/live/?channel=1137
sensor.epg_canalpluslive4_fr | Canal+ Live 4 | https://www.canalplus.com/live/?channel=1138
sensor.epg_canalpluslive5_fr | Canal+ Live 5 | https://www.canalplus.com/live/?channel=1139
sensor.epg_canalpluslive6_fr | Canal+ Live 6 | https://www.canalplus.com/live/?channel=1140
sensor.epg_canalpluslive7_fr | Canal+ Live 7 | https://www.canalplus.com/live/?channel=1141
sensor.epg_canalpluslive8_fr | Canal+ Live 8 | https://www.canalplus.com/live/?channel=1142
sensor.epg_canalpluslive9_fr | Canal+ Live 9 | https://www.canalplus.com/live/?channel=1143
sensor.epg_canalpluspremierleague_fr | Canal+ Premier League | https://www.canalplus.com/live/?channel=815
sensor.epg_canalplusseries_fr | Canal+ Series | https://www.canalplus.com/live/?channel=481
sensor.epg_canalplussport_fr | Canal+ Sport | https://www.canalplus.com/live/?channel=177
sensor.epg_canalplussport360_fr | Canal+ Sport 360 | https://www.canalplus.com/live/?channel=83
sensor.epg_canal9_fr | Canal9 | https://www.canalplus.com/live/?channel=768
sensor.epg_rougetv_ch | CARAC 1 HD | https://www.canalplus.com/live/?channel=878
sensor.epg_cartoonnetwork_fr | Cartoon Network | https://www.canalplus.com/live/?channel=502
sensor.epg_boing_fr | Cartoonito | https://www.canalplus.com/live/?channel=1096
sensor.epg_chaineevenement_fr | Chaine Evenement | https://www.canalplus.com/live/?channel=289
sensor.epg_chasseetpeche_fr | Chasse et Pêche | https://www.canalplus.com/live/?channel=681
sensor.epg_chevaltv_fr | Cheval TV | https://www.canalplus.com/live/?channel=1182
sensor.epg_cineplusclassic_fr | Ciné+ Classic | https://www.canalplus.com/live/?channel=531
sensor.epg_cineplusemotion_fr | Ciné+ Emotion | https://www.canalplus.com/live/?channel=396
sensor.epg_cineplusfamiz_fr | Ciné+ Family | https://www.canalplus.com/live/?channel=533
sensor.epg_cineplusclub_fr | Ciné+ Festival | https://www.canalplus.com/live/?channel=532
sensor.epg_cineplusfrisson_fr | Ciné+ Frisson | https://www.canalplus.com/live/?channel=398
sensor.epg_cnews_fr | CNews | https://www.canalplus.com/live/?channel=480
sensor.epg_cnewsprime_fr | CNews Prime | https://www.canalplus.com/live/?channel=1172
sensor.epg_comedieplus_fr | Comedie+ | https://www.canalplus.com/live/?channel=534
sensor.epg_comedycentral_fr | Comedy Central | https://www.canalplus.com/live/?channel=806
sensor.epg_cstar_fr | CStar | https://www.canalplus.com/live/?channel=513
sensor.epg_cstarhitsfrance_fr | CStar Hits France | https://www.canalplus.com/live/?channel=723
sensor.epg_dazn_fr | DAZN 1 | https://www.canalplus.com/live/?channel=1077
sensor.epg_discoverychannel_fr | Discovery Channel | https://www.canalplus.com/live/?channel=174
sensor.epg_discoveryinvestigation_fr | Discovery Investigation | https://www.canalplus.com/live/?channel=1098
sensor.epg_dorceltv_fr | DorcelTV | https://www.canalplus.com/live/?channel=536
sensor.epg_dorcelxxx_fr | DorcelXXX | https://www.canalplus.com/live/?channel=537
sensor.epg_equidia_fr | Equidia | https://www.canalplus.com/live/?channel=540
sensor.epg_euronews_fr | Euronews | https://www.canalplus.com/live/?channel=324
sensor.epg_europe1tv_fr | Europe 1 TV | https://www.canalplus.com/live/?channel=1173
sensor.epg_eurosport1_fr | Eurosport 1 | https://www.canalplus.com/live/?channel=101
sensor.epg_eurosport2_fr | Eurosport 2 | https://www.canalplus.com/live/?channel=436
sensor.epg_eurosport3601_fr | Eurosport 360 - 1 | https://www.canalplus.com/live/?channel=635
sensor.epg_eurosport3602_fr | Eurosport 360 - 2 | https://www.canalplus.com/live/?channel=636
sensor.epg_eurosport3603_fr | Eurosport 360 - 3 | https://www.canalplus.com/live/?channel=637
sensor.epg_eurosport3604_fr | Eurosport 360 - 4 | https://www.canalplus.com/live/?channel=638
sensor.epg_eurosport3605_fr | Eurosport 360 - 5 | https://www.canalplus.com/live/?channel=650
sensor.epg_eurosport3606_fr | Eurosport 360 - 6 | https://www.canalplus.com/live/?channel=651
sensor.epg_eurosport3607_fr | Eurosport 360 - 7 | https://www.canalplus.com/live/?channel=652
sensor.epg_eurosport3608_fr | Eurosport 360 - 8 | https://www.canalplus.com/live/?channel=653
sensor.epg_eurosport36010_fr | EUROSPORT 360 10 | https://www.canalplus.com/live/?channel=1106
sensor.epg_eurosport36011_fr | EUROSPORT 360 11 | https://www.canalplus.com/live/?channel=1107
sensor.epg_eurosport36012_fr | EUROSPORT 360 12 | https://www.canalplus.com/live/?channel=1108
sensor.epg_eurosport36013_fr | EUROSPORT 360 13 | https://www.canalplus.com/live/?channel=1109
sensor.epg_eurosport36014_fr | EUROSPORT 360 14 | https://www.canalplus.com/live/?channel=1110
sensor.epg_eurosport36015_fr | EUROSPORT 360 15 | https://www.canalplus.com/live/?channel=1111
sensor.epg_eurosport36016_fr | EUROSPORT 360 16 | https://www.canalplus.com/live/?channel=1112
sensor.epg_eurosport36017_fr | EUROSPORT 360 17 | https://www.canalplus.com/live/?channel=1113
sensor.epg_eurosport36018_fr | EUROSPORT 360 18 | https://www.canalplus.com/live/?channel=1114
sensor.epg_eurosport36019_fr | EUROSPORT 360 19 | https://www.canalplus.com/live/?channel=1115
sensor.epg_eurosport36020_fr | EUROSPORT 360 20 | https://www.canalplus.com/live/?channel=1116
sensor.epg_eurosport36021_fr | EUROSPORT 360 21 | https://www.canalplus.com/live/?channel=1117
sensor.epg_eurosport36022_fr | EUROSPORT 360 22 | https://www.canalplus.com/live/?channel=1118
sensor.epg_eurosport36023_fr | EUROSPORT 360 23 | https://www.canalplus.com/live/?channel=1119
sensor.epg_eurosport36024_fr | EUROSPORT 360 24 | https://www.canalplus.com/live/?channel=1120
sensor.epg_eurosport36025_fr | EUROSPORT 360 25 | https://www.canalplus.com/live/?channel=1121
sensor.epg_eurosport36026_fr | EUROSPORT 360 26 | https://www.canalplus.com/live/?channel=1122
sensor.epg_eurosport36027_fr | EUROSPORT 360 27 | https://www.canalplus.com/live/?channel=1123
sensor.epg_eurosport36028_fr | EUROSPORT 360 28 | https://www.canalplus.com/live/?channel=1124
sensor.epg_eurosport36029_fr | EUROSPORT 360 29 | https://www.canalplus.com/live/?channel=1125
sensor.epg_eurosport36030_fr | EUROSPORT 360 30 | https://www.canalplus.com/live/?channel=1126
sensor.epg_eurosport36031_fr | EUROSPORT 360 31 | https://www.canalplus.com/live/?channel=1127
sensor.epg_eurosport36032_fr | EUROSPORT 360 32 | https://www.canalplus.com/live/?channel=1128
sensor.epg_eurosport3609_fr | EUROSPORT 360 9 | https://www.canalplus.com/live/?channel=1105
sensor.epg_france2_fr | France 2 | https://www.canalplus.com/live/?channel=26
sensor.epg_france24_fr | France 24 | https://www.canalplus.com/live/?channel=310
sensor.epg_france3_fr | France 3 | https://www.canalplus.com/live/?channel=543
sensor.epg_france3alpes_fr | France 3 - Alpes | https://www.canalplus.com/live/?channel=926
sensor.epg_france3alsace_fr | France 3 - Alsace | https://www.canalplus.com/live/?channel=941
sensor.epg_france3aquitaine_fr | France 3 - Aquitaine | https://www.canalplus.com/live/?channel=922
sensor.epg_france3auvergne_fr | France 3 - Auvergne | https://www.canalplus.com/live/?channel=924
sensor.epg_france3bassenormandie_fr | France 3 - Basse-Normandie | https://www.canalplus.com/live/?channel=923
sensor.epg_france3bourgogne_fr | France 3 - Bourgogne | https://www.canalplus.com/live/?channel=925
sensor.epg_france3bretagne_fr | France 3 - Bretagne | https://www.canalplus.com/live/?channel=939
sensor.epg_france3centre_fr | France 3 - Centre | https://www.canalplus.com/live/?channel=935
sensor.epg_france3champagneardenne_fr | France 3 - Champagne-Ardenne | https://www.canalplus.com/live/?channel=938
sensor.epg_france3corseviastella_fr | France 3 - Corse | https://www.canalplus.com/live/?channel=943
sensor.epg_france3cotedazur_fr | France 3 - Côte d'Azur | https://www.canalplus.com/live/?channel=934
sensor.epg_france3franchecomte_fr | France 3 - Franche-Comté | https://www.canalplus.com/live/?channel=921
sensor.epg_france3hautenormandie_fr | France 3 - Haute-Normandie | https://www.canalplus.com/live/?channel=940
sensor.epg_france3languedoc_fr | France 3 - Languedoc | https://www.canalplus.com/live/?channel=931
sensor.epg_france3limousin_fr | France 3 - Limousin | https://www.canalplus.com/live/?channel=928
sensor.epg_france3lorraine_fr | France 3 - Lorraine | https://www.canalplus.com/live/?channel=932
sensor.epg_france3midipyrenees_fr | France 3 - Midi-Pyrénées | https://www.canalplus.com/live/?channel=942
sensor.epg_france3nordpasdecalais_fr | France 3 - Nord Pas-de-Calais | https://www.canalplus.com/live/?channel=927
sensor.epg_france3parisidf_fr | France 3 - Paris Ile-de-France | https://www.canalplus.com/live/?channel=936
sensor.epg_france3paysdelaloire_fr | France 3 - Pays de Loire | https://www.canalplus.com/live/?channel=933
sensor.epg_france3picardie_fr | France 3 - Picardie | https://www.canalplus.com/live/?channel=920
sensor.epg_france3poitoucharentes_fr | France 3 - Poitou-Charentes | https://www.canalplus.com/live/?channel=937
sensor.epg_france3provencealpes_fr | France 3 - Provence Alpes | https://www.canalplus.com/live/?channel=930
sensor.epg_france3rhonealpes_fr | France 3 - Rhône-Alpes | https://www.canalplus.com/live/?channel=929
sensor.epg_france3nouvelleaquitaine_fr | France 3 Nouvelle Aquitaine | https://www.canalplus.com/live/?channel=998
sensor.epg_france4_fr | France 4 | https://www.canalplus.com/live/?channel=544
sensor.epg_france5_fr | France 5 | https://www.canalplus.com/live/?channel=545
sensor.epg_francetvdocs_fr | France TV Docs | https://www.canalplus.com/live/?channel=1159
sensor.epg_francetvseries_fr | France TV Séries | https://www.canalplus.com/live/?channel=1092
sensor.epg_franceinfo_fr | franceinfo: | https://www.canalplus.com/live/?channel=670
sensor.epg_golfplus_fr | Golf+ | https://www.canalplus.com/live/?channel=378
sensor.epg_gulli_fr | Gulli | https://www.canalplus.com/live/?channel=549
sensor.epg_histoire_fr | Histoire | https://www.canalplus.com/live/?channel=550
sensor.epg_i24news_fr | i24 news | https://www.canalplus.com/live/?channel=362
sensor.epg_infosportplus_fr | InfosportPlus | https://www.canalplus.com/live/?channel=551
sensor.epg_kto_fr | KTO | https://www.canalplus.com/live/?channel=102
sensor.epg_lequipe21_fr | La chaine l’Équipe | https://www.canalplus.com/live/?channel=451
sensor.epg_lachainemeteo_fr | LaChaineMeteo | https://www.canalplus.com/live/?channel=552
sensor.epg_lci_fr | LCI | https://www.canalplus.com/live/?channel=553
sensor.epg_lachaineparlementaire_fr | LCP | https://www.canalplus.com/live/?channel=554
sensor.epg_viagrandparis_fr | Le Figaro TV | https://www.canalplus.com/live/?channel=1102
sensor.epg_ligue1plus3_fr | Ligue 1+ 3 | https://www.canalplus.com/live/?channel=1174
sensor.epg_ligue1plus4_fr | Ligue 1+ 4 | https://www.canalplus.com/live/?channel=1179
sensor.epg_ligue1plus5_fr | Ligue 1+ 5 | https://www.canalplus.com/live/?channel=1180
sensor.epg_m6_fr | M6 | https://www.canalplus.com/live/?channel=313
sensor.epg_m6music_fr | M6 Music | https://www.canalplus.com/live/?channel=352
sensor.epg_mangas_fr | Mangas | https://www.canalplus.com/live/?channel=613
sensor.epg_manx_fr | ManX | https://www.canalplus.com/live/?channel=672
sensor.epg_mcm_fr | MCM | https://www.canalplus.com/live/?channel=556
sensor.epg_melody_fr | MELODY TV | https://www.canalplus.com/live/?channel=580
sensor.epg_mezzo_fr | Mezzo | https://www.canalplus.com/live/?channel=560
sensor.epg_mezzolive_fr | Mezzo Live HD | https://www.canalplus.com/live/?channel=268
sensor.epg_es1_fr | MGG TV | https://www.canalplus.com/live/?channel=819
sensor.epg_mieux_fr | MIEUX | https://www.canalplus.com/live/?channel=1181
sensor.epg_mtv_fr | MTV | https://www.canalplus.com/live/?channel=470
sensor.epg_museum_fr | MUSEUM TV | https://www.canalplus.com/live/?channel=678
sensor.epg_nickelodeon_fr | Nickelodeon | https://www.canalplus.com/live/?channel=591
sensor.epg_nickelodeonjunior_fr | Nickelodeon Junior | https://www.canalplus.com/live/?channel=593
sensor.epg_nickelodeon4teen_fr | Nickelodeon Teen | https://www.canalplus.com/live/?channel=518
sensor.epg_nickelodeonplus1_fr | Nickelodeon+1 | https://www.canalplus.com/live/?channel=680
sensor.epg_nollywoodtv_fr | Nollywood TV | https://www.canalplus.com/live/?channel=527
sensor.epg_novelastv_fr | NOVELAS | https://www.canalplus.com/live/?channel=693
sensor.epg_novo19_fr | NOVO19 | https://www.canalplus.com/live/?channel=1168
sensor.epg_nrjhits_fr | NRJ Hits | https://www.canalplus.com/live/?channel=569
sensor.epg_cinepluspremier_fr | OCS | https://www.canalplus.com/live/?channel=322
sensor.epg_olympiatv_fr | OlympiaTV | https://www.canalplus.com/live/?channel=813
sensor.epg_parispremiere_fr | Paris Première | https://www.canalplus.com/live/?channel=294
sensor.epg_piwi_fr | Piwi+ | https://www.canalplus.com/live/?channel=576
sensor.epg_planeteplus_fr | Planete+ | https://www.canalplus.com/live/?channel=270
sensor.epg_planeteaction_fr | Planete+ Aventure | https://www.canalplus.com/live/?channel=588
sensor.epg_planetejustice_fr | Planète+ Crime Investigation | https://www.canalplus.com/live/?channel=587
sensor.epg_polarplus_fr | Polar+ | https://www.canalplus.com/live/?channel=692
sensor.epg_rfmtv_fr | RFM TV | https://www.canalplus.com/live/?channel=557
sensor.epg_rmcdecouverte_fr | RMC Découverte | https://www.canalplus.com/live/?channel=595
sensor.epg_cherie25_fr | RMC Life | https://www.canalplus.com/live/?channel=440
sensor.epg_rmcsport1_fr | RMC Sport 1 | https://www.canalplus.com/live/?channel=732
sensor.epg_rmcsport2_fr | RMC Sport 2 | https://www.canalplus.com/live/?channel=733
sensor.epg_numero23_fr | RMC STORY | https://www.canalplus.com/live/?channel=571
sensor.epg_rtl9_fr | RTL9 | https://www.canalplus.com/live/?channel=505
sensor.epg_rtsun_ch | RTS 1 | https://www.canalplus.com/live/?channel=770
sensor.epg_rtsdeux_ch | RTS 2 | https://www.canalplus.com/live/?channel=771
sensor.epg_seasons_fr | Seasons | https://www.canalplus.com/live/?channel=577
sensor.epg_serieclub_fr | SERIE CLUB | https://www.canalplus.com/live/?channel=356
sensor.epg_sportenfrance_fr | Sport en France | https://www.canalplus.com/live/?channel=1080
sensor.epg_t18_fr | T18 | https://www.canalplus.com/live/?channel=1167
sensor.epg_tcm_fr | TCM Cinéma | https://www.canalplus.com/live/?channel=374
sensor.epg_teletoonplus1_fr | Télétoon +1 | https://www.canalplus.com/live/?channel=582
sensor.epg_teletoonplus_fr | TéléToon+ | https://www.canalplus.com/live/?channel=581
sensor.epg_teva_fr | Téva | https://www.canalplus.com/live/?channel=292
sensor.epg_tf1_fr | TF1 | https://www.canalplus.com/live/?channel=312
sensor.epg_tf1seriesfilms_fr | TF1 Séries-Films | https://www.canalplus.com/live/?channel=526
sensor.epg_nt1_fr | TFX | https://www.canalplus.com/live/?channel=570
sensor.epg_tiji_fr | TIJI | https://www.canalplus.com/live/?channel=583
sensor.epg_discoveryscience_fr | TLC | https://www.canalplus.com/live/?channel=1097
sensor.epg_tmc_fr | TMC | https://www.canalplus.com/live/?channel=584
sensor.epg_toutehistoire_fr | Toute l'Histoire | https://www.canalplus.com/live/?channel=620
sensor.epg_tracelatina_fr | Trace Latina | https://www.canalplus.com/live/?channel=784
sensor.epg_traceurban_fr | Trace Urban | https://www.canalplus.com/live/?channel=585
sensor.epg_tvbreizh_fr | TV Breizh | https://www.canalplus.com/live/?channel=586
sensor.epg_tv5monde_fr | TV5 Monde | https://www.canalplus.com/live/?channel=520
sensor.epg_uniontv_fr | UNION TV | https://www.canalplus.com/live/?channel=1082
sensor.epg_ushuaiatv_fr | Ushuaia TV | https://www.canalplus.com/live/?channel=142
sensor.epg_w9_fr | W9 | https://www.canalplus.com/live/?channel=296
sensor.epg_toonami_fr | Warner TV Next | https://www.canalplus.com/live/?channel=1095
sensor.epg_warnertv_fr | WarnerTV | https://www.canalplus.com/live/?channel=694
sensor.epg_xxl_fr | XXL | https://www.canalplus.com/live/?channel=616
```

</details>

## Table

| Channel | Entity | Number |
|---|---|---|
| 2M Maroc | `sensor.epg_2mmonde_fr` | 54 |
| 6ter | `sensor.epg_6ter_fr` | 521 |
| 8 Mont Blanc | `sensor.epg_8montblanc_fr` | 262 |
| AB1 | `sensor.epg_ab1_fr` | 611 |
| Action | `sensor.epg_action_fr` | 504 |
| Animaux | `sensor.epg_animaux_fr` | 503 |
| Arte | `sensor.epg_arte_fr` | 154 |
| Astrocenter TV | `sensor.epg_astrocenter_fr` | 632 |
| Automoto la chaine | `sensor.epg_abmoteurs_fr` | 612 |
| beIN SPORTS 1 | `sensor.epg_beinsports1_fr` | 381 |
| beIN SPORTS 2 | `sensor.epg_beinsports2_fr` | 384 |
| beIN SPORTS 3 | `sensor.epg_beinsports3_fr` | 516 |
| beIN SPORTS MAX 10 | `sensor.epg_beinsportsmax10_fr` | 605 |
| beIN SPORTS MAX 4 | `sensor.epg_beinsportsmax4_fr` | 596 |
| beIN SPORTS MAX 5 | `sensor.epg_beinsportsmax5_fr` | 597 |
| beIN SPORTS MAX 6 | `sensor.epg_beinsportsmax6_fr` | 598 |
| beIN SPORTS MAX 7 | `sensor.epg_beinsportsmax7_fr` | 599 |
| beIN SPORTS MAX 8 | `sensor.epg_beinsportsmax8_fr` | 603 |
| beIN SPORTS MAX 9 | `sensor.epg_beinsportsmax9_fr` | 604 |
| BFM Business | `sensor.epg_bfmbusiness_fr` | 645 |
| BFM TV | `sensor.epg_bfmtv_fr` | 633 |
| Boomerang | `sensor.epg_boomerang_fr` | 530 |
| CANAL J | `sensor.epg_canalj_fr` | 525 |
| Canal+ | `sensor.epg_canalplus_fr` | 301 |
| CANAL+ BOX OFFICE | `sensor.epg_canalplusboxoffice_fr` | 1074 |
| Canal+ Cinema | `sensor.epg_canalpluscinema_fr` | 198 |
| Canal+ Docs | `sensor.epg_canalplusdocs_fr` | 899 |
| Canal+ Foot | `sensor.epg_canalplusfoot_fr` | 19 |
| Canal+ Grand Ecran | `sensor.epg_canalplusgrandecran_fr` | 900 |
| Canal+ Kids | `sensor.epg_canalpluskids_fr` | 259 |
| Canal+ Live 1 | `sensor.epg_canalpluslive1_fr` | 1135 |
| Canal+ Live 10 | `sensor.epg_canalpluslive10_fr` | 1144 |
| Canal+ Live 11 | `sensor.epg_canalpluslive11_fr` | 1145 |
| Canal+ Live 12 | `sensor.epg_canalpluslive12_fr` | 1146 |
| Canal+ Live 13 | `sensor.epg_canalpluslive13_fr` | 1147 |
| Canal+ Live 14 | `sensor.epg_canalpluslive14_fr` | 1148 |
| Canal+ Live 15 | `sensor.epg_canalpluslive15_fr` | 1149 |
| Canal+ Live 16 | `sensor.epg_canalpluslive16_fr` | 1150 |
| Canal+ Live 17 | `sensor.epg_canalpluslive17_fr` | 1151 |
| Canal+ Live 18 | `sensor.epg_canalpluslive18_fr` | 1152 |
| Canal+ Live 19 | `sensor.epg_canalpluslive19_fr` | 1153 |
| Canal+ Live 2 | `sensor.epg_canalpluslive2_fr` | 1136 |
| Canal+ Live 3 | `sensor.epg_canalpluslive3_fr` | 1137 |
| Canal+ Live 4 | `sensor.epg_canalpluslive4_fr` | 1138 |
| Canal+ Live 5 | `sensor.epg_canalpluslive5_fr` | 1139 |
| Canal+ Live 6 | `sensor.epg_canalpluslive6_fr` | 1140 |
| Canal+ Live 7 | `sensor.epg_canalpluslive7_fr` | 1141 |
| Canal+ Live 8 | `sensor.epg_canalpluslive8_fr` | 1142 |
| Canal+ Live 9 | `sensor.epg_canalpluslive9_fr` | 1143 |
| Canal+ Premier League | `sensor.epg_canalpluspremierleague_fr` | 815 |
| Canal+ Series | `sensor.epg_canalplusseries_fr` | 481 |
| Canal+ Sport | `sensor.epg_canalplussport_fr` | 177 |
| Canal+ Sport 360 | `sensor.epg_canalplussport360_fr` | 83 |
| Canal9 | `sensor.epg_canal9_fr` | 768 |
| CARAC 1 HD | `sensor.epg_rougetv_ch` | 878 |
| Cartoon Network | `sensor.epg_cartoonnetwork_fr` | 502 |
| Cartoonito | `sensor.epg_boing_fr` | 1096 |
| Chaine Evenement | `sensor.epg_chaineevenement_fr` | 289 |
| Chasse et Pêche | `sensor.epg_chasseetpeche_fr` | 681 |
| Cheval TV | `sensor.epg_chevaltv_fr` | 1182 |
| Ciné+ Classic | `sensor.epg_cineplusclassic_fr` | 531 |
| Ciné+ Emotion | `sensor.epg_cineplusemotion_fr` | 396 |
| Ciné+ Family | `sensor.epg_cineplusfamiz_fr` | 533 |
| Ciné+ Festival | `sensor.epg_cineplusclub_fr` | 532 |
| Ciné+ Frisson | `sensor.epg_cineplusfrisson_fr` | 398 |
| CNews | `sensor.epg_cnews_fr` | 480 |
| CNews Prime | `sensor.epg_cnewsprime_fr` | 1172 |
| Comedie+ | `sensor.epg_comedieplus_fr` | 534 |
| Comedy Central | `sensor.epg_comedycentral_fr` | 806 |
| CStar | `sensor.epg_cstar_fr` | 513 |
| CStar Hits France | `sensor.epg_cstarhitsfrance_fr` | 723 |
| DAZN 1 | `sensor.epg_dazn_fr` | 1077 |
| Discovery Channel | `sensor.epg_discoverychannel_fr` | 174 |
| Discovery Investigation | `sensor.epg_discoveryinvestigation_fr` | 1098 |
| DorcelTV | `sensor.epg_dorceltv_fr` | 536 |
| DorcelXXX | `sensor.epg_dorcelxxx_fr` | 537 |
| Equidia | `sensor.epg_equidia_fr` | 540 |
| Euronews | `sensor.epg_euronews_fr` | 324 |
| Europe 1 TV | `sensor.epg_europe1tv_fr` | 1173 |
| Eurosport 1 | `sensor.epg_eurosport1_fr` | 101 |
| Eurosport 2 | `sensor.epg_eurosport2_fr` | 436 |
| Eurosport 360 - 1 | `sensor.epg_eurosport3601_fr` | 635 |
| Eurosport 360 - 2 | `sensor.epg_eurosport3602_fr` | 636 |
| Eurosport 360 - 3 | `sensor.epg_eurosport3603_fr` | 637 |
| Eurosport 360 - 4 | `sensor.epg_eurosport3604_fr` | 638 |
| Eurosport 360 - 5 | `sensor.epg_eurosport3605_fr` | 650 |
| Eurosport 360 - 6 | `sensor.epg_eurosport3606_fr` | 651 |
| Eurosport 360 - 7 | `sensor.epg_eurosport3607_fr` | 652 |
| Eurosport 360 - 8 | `sensor.epg_eurosport3608_fr` | 653 |
| EUROSPORT 360 10 | `sensor.epg_eurosport36010_fr` | 1106 |
| EUROSPORT 360 11 | `sensor.epg_eurosport36011_fr` | 1107 |
| EUROSPORT 360 12 | `sensor.epg_eurosport36012_fr` | 1108 |
| EUROSPORT 360 13 | `sensor.epg_eurosport36013_fr` | 1109 |
| EUROSPORT 360 14 | `sensor.epg_eurosport36014_fr` | 1110 |
| EUROSPORT 360 15 | `sensor.epg_eurosport36015_fr` | 1111 |
| EUROSPORT 360 16 | `sensor.epg_eurosport36016_fr` | 1112 |
| EUROSPORT 360 17 | `sensor.epg_eurosport36017_fr` | 1113 |
| EUROSPORT 360 18 | `sensor.epg_eurosport36018_fr` | 1114 |
| EUROSPORT 360 19 | `sensor.epg_eurosport36019_fr` | 1115 |
| EUROSPORT 360 20 | `sensor.epg_eurosport36020_fr` | 1116 |
| EUROSPORT 360 21 | `sensor.epg_eurosport36021_fr` | 1117 |
| EUROSPORT 360 22 | `sensor.epg_eurosport36022_fr` | 1118 |
| EUROSPORT 360 23 | `sensor.epg_eurosport36023_fr` | 1119 |
| EUROSPORT 360 24 | `sensor.epg_eurosport36024_fr` | 1120 |
| EUROSPORT 360 25 | `sensor.epg_eurosport36025_fr` | 1121 |
| EUROSPORT 360 26 | `sensor.epg_eurosport36026_fr` | 1122 |
| EUROSPORT 360 27 | `sensor.epg_eurosport36027_fr` | 1123 |
| EUROSPORT 360 28 | `sensor.epg_eurosport36028_fr` | 1124 |
| EUROSPORT 360 29 | `sensor.epg_eurosport36029_fr` | 1125 |
| EUROSPORT 360 30 | `sensor.epg_eurosport36030_fr` | 1126 |
| EUROSPORT 360 31 | `sensor.epg_eurosport36031_fr` | 1127 |
| EUROSPORT 360 32 | `sensor.epg_eurosport36032_fr` | 1128 |
| EUROSPORT 360 9 | `sensor.epg_eurosport3609_fr` | 1105 |
| France 2 | `sensor.epg_france2_fr` | 26 |
| France 24 | `sensor.epg_france24_fr` | 310 |
| France 3 | `sensor.epg_france3_fr` | 543 |
| France 3 - Alpes | `sensor.epg_france3alpes_fr` | 926 |
| France 3 - Alsace | `sensor.epg_france3alsace_fr` | 941 |
| France 3 - Aquitaine | `sensor.epg_france3aquitaine_fr` | 922 |
| France 3 - Auvergne | `sensor.epg_france3auvergne_fr` | 924 |
| France 3 - Basse-Normandie | `sensor.epg_france3bassenormandie_fr` | 923 |
| France 3 - Bourgogne | `sensor.epg_france3bourgogne_fr` | 925 |
| France 3 - Bretagne | `sensor.epg_france3bretagne_fr` | 939 |
| France 3 - Centre | `sensor.epg_france3centre_fr` | 935 |
| France 3 - Champagne-Ardenne | `sensor.epg_france3champagneardenne_fr` | 938 |
| France 3 - Corse | `sensor.epg_france3corseviastella_fr` | 943 |
| France 3 - Côte d'Azur | `sensor.epg_france3cotedazur_fr` | 934 |
| France 3 - Franche-Comté | `sensor.epg_france3franchecomte_fr` | 921 |
| France 3 - Haute-Normandie | `sensor.epg_france3hautenormandie_fr` | 940 |
| France 3 - Languedoc | `sensor.epg_france3languedoc_fr` | 931 |
| France 3 - Limousin | `sensor.epg_france3limousin_fr` | 928 |
| France 3 - Lorraine | `sensor.epg_france3lorraine_fr` | 932 |
| France 3 - Midi-Pyrénées | `sensor.epg_france3midipyrenees_fr` | 942 |
| France 3 - Nord Pas-de-Calais | `sensor.epg_france3nordpasdecalais_fr` | 927 |
| France 3 - Paris Ile-de-France | `sensor.epg_france3parisidf_fr` | 936 |
| France 3 - Pays de Loire | `sensor.epg_france3paysdelaloire_fr` | 933 |
| France 3 - Picardie | `sensor.epg_france3picardie_fr` | 920 |
| France 3 - Poitou-Charentes | `sensor.epg_france3poitoucharentes_fr` | 937 |
| France 3 - Provence Alpes | `sensor.epg_france3provencealpes_fr` | 930 |
| France 3 - Rhône-Alpes | `sensor.epg_france3rhonealpes_fr` | 929 |
| France 3 Nouvelle Aquitaine | `sensor.epg_france3nouvelleaquitaine_fr` | 998 |
| France 4 | `sensor.epg_france4_fr` | 544 |
| France 5 | `sensor.epg_france5_fr` | 545 |
| France TV Docs | `sensor.epg_francetvdocs_fr` | 1159 |
| France TV Séries | `sensor.epg_francetvseries_fr` | 1092 |
| franceinfo: | `sensor.epg_franceinfo_fr` | 670 |
| Golf+ | `sensor.epg_golfplus_fr` | 378 |
| Gulli | `sensor.epg_gulli_fr` | 549 |
| Histoire | `sensor.epg_histoire_fr` | 550 |
| i24 news | `sensor.epg_i24news_fr` | 362 |
| InfosportPlus | `sensor.epg_infosportplus_fr` | 551 |
| KTO | `sensor.epg_kto_fr` | 102 |
| La chaine l’Équipe | `sensor.epg_lequipe21_fr` | 451 |
| LaChaineMeteo | `sensor.epg_lachainemeteo_fr` | 552 |
| LCI | `sensor.epg_lci_fr` | 553 |
| LCP | `sensor.epg_lachaineparlementaire_fr` | 554 |
| Le Figaro TV | `sensor.epg_viagrandparis_fr` | 1102 |
| Ligue 1+ 3 | `sensor.epg_ligue1plus3_fr` | 1174 |
| Ligue 1+ 4 | `sensor.epg_ligue1plus4_fr` | 1179 |
| Ligue 1+ 5 | `sensor.epg_ligue1plus5_fr` | 1180 |
| M6 | `sensor.epg_m6_fr` | 313 |
| M6 Music | `sensor.epg_m6music_fr` | 352 |
| Mangas | `sensor.epg_mangas_fr` | 613 |
| ManX | `sensor.epg_manx_fr` | 672 |
| MCM | `sensor.epg_mcm_fr` | 556 |
| MELODY TV | `sensor.epg_melody_fr` | 580 |
| Mezzo | `sensor.epg_mezzo_fr` | 560 |
| Mezzo Live HD | `sensor.epg_mezzolive_fr` | 268 |
| MGG TV | `sensor.epg_es1_fr` | 819 |
| MIEUX | `sensor.epg_mieux_fr` | 1181 |
| MTV | `sensor.epg_mtv_fr` | 470 |
| MUSEUM TV | `sensor.epg_museum_fr` | 678 |
| Nickelodeon | `sensor.epg_nickelodeon_fr` | 591 |
| Nickelodeon Junior | `sensor.epg_nickelodeonjunior_fr` | 593 |
| Nickelodeon Teen | `sensor.epg_nickelodeon4teen_fr` | 518 |
| Nickelodeon+1 | `sensor.epg_nickelodeonplus1_fr` | 680 |
| Nollywood TV | `sensor.epg_nollywoodtv_fr` | 527 |
| NOVELAS | `sensor.epg_novelastv_fr` | 693 |
| NOVO19 | `sensor.epg_novo19_fr` | 1168 |
| NRJ Hits | `sensor.epg_nrjhits_fr` | 569 |
| OCS | `sensor.epg_cinepluspremier_fr` | 322 |
| OlympiaTV | `sensor.epg_olympiatv_fr` | 813 |
| Paris Première | `sensor.epg_parispremiere_fr` | 294 |
| Piwi+ | `sensor.epg_piwi_fr` | 576 |
| Planete+ | `sensor.epg_planeteplus_fr` | 270 |
| Planete+ Aventure | `sensor.epg_planeteaction_fr` | 588 |
| Planète+ Crime Investigation | `sensor.epg_planetejustice_fr` | 587 |
| Polar+ | `sensor.epg_polarplus_fr` | 692 |
| RFM TV | `sensor.epg_rfmtv_fr` | 557 |
| RMC Découverte | `sensor.epg_rmcdecouverte_fr` | 595 |
| RMC Life | `sensor.epg_cherie25_fr` | 440 |
| RMC Sport 1 | `sensor.epg_rmcsport1_fr` | 732 |
| RMC Sport 2 | `sensor.epg_rmcsport2_fr` | 733 |
| RMC STORY | `sensor.epg_numero23_fr` | 571 |
| RTL9 | `sensor.epg_rtl9_fr` | 505 |
| RTS 1 | `sensor.epg_rtsun_ch` | 770 |
| RTS 2 | `sensor.epg_rtsdeux_ch` | 771 |
| Seasons | `sensor.epg_seasons_fr` | 577 |
| SERIE CLUB | `sensor.epg_serieclub_fr` | 356 |
| Sport en France | `sensor.epg_sportenfrance_fr` | 1080 |
| T18 | `sensor.epg_t18_fr` | 1167 |
| TCM Cinéma | `sensor.epg_tcm_fr` | 374 |
| Télétoon +1 | `sensor.epg_teletoonplus1_fr` | 582 |
| TéléToon+ | `sensor.epg_teletoonplus_fr` | 581 |
| Téva | `sensor.epg_teva_fr` | 292 |
| TF1 | `sensor.epg_tf1_fr` | 312 |
| TF1 Séries-Films | `sensor.epg_tf1seriesfilms_fr` | 526 |
| TFX | `sensor.epg_nt1_fr` | 570 |
| TIJI | `sensor.epg_tiji_fr` | 583 |
| TLC | `sensor.epg_discoveryscience_fr` | 1097 |
| TMC | `sensor.epg_tmc_fr` | 584 |
| Toute l'Histoire | `sensor.epg_toutehistoire_fr` | 620 |
| Trace Latina | `sensor.epg_tracelatina_fr` | 784 |
| Trace Urban | `sensor.epg_traceurban_fr` | 585 |
| TV Breizh | `sensor.epg_tvbreizh_fr` | 586 |
| TV5 Monde | `sensor.epg_tv5monde_fr` | 520 |
| UNION TV | `sensor.epg_uniontv_fr` | 1082 |
| Ushuaia TV | `sensor.epg_ushuaiatv_fr` | 142 |
| W9 | `sensor.epg_w9_fr` | 296 |
| Warner TV Next | `sensor.epg_toonami_fr` | 1095 |
| WarnerTV | `sensor.epg_warnertv_fr` | 694 |
| XXL | `sensor.epg_xxl_fr` | 616 |
