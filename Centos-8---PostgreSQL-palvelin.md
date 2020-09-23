## Käyttöjärjestelmän asennuksen jälkeen, Webmin- asennus.
Luodaan nanolla repositorio-tiedosto, jonka sisältö on:

```
[Webmin]

name=Webmin Distribution Neutral

#baseurl=https://download.webmin.com/download/yum

mirrorlist=https://download.webmin.com/download/yum/mirrolist

enabled=1

```
Tallennetaan ja suljetaan nano.

Tuodaan GPG_avain komennolla:

```
rpm --import http://www.webmin.com/jcameron-key.asc
```

Asennetaan viimeisin Webmin:

```
dnf install webmin
```

Kytkedytään selaimella Webminiin osoitteella 192.168.196.142:10000