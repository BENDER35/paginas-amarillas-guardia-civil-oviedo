# 📒 Oviedoko Guardia Zibilaren Orri Horiak

Oviedoko (Asturias) **Guardia Zibilaren** kontaktu-datuak eta
**erreferentziazko pertsonak** bilatzeko tresna, bi bertsio baliokiderekin:

| Plataforma | Teknologia | Karpeta | Exekutagarria |
|---|---|---|---|
| 🐧 **Linux** | ☕ Java 17+ (mendekotasunik gabe) | [`linux-java/`](../linux-java/) | `buscador.jar` |
| 🪟 **Windows** | .NET 8 (C#) | [`windows-dotnet/`](../windows-dotnet/) | `BuscadorGuardiaCivilOvo.exe` (.NET multiplataforma da: bertsio bera Linux/macOSen ere probatzen da) |

**28 kontaktu** 2026-12-10ean egiaztatuak: 20 zerbitzu/bulego eta
**karguaren arabera identifikatutako** 8 erreferentziazko pertsona
(postuaren buruzagitza, Arma Esku-hartzea, Trafiko Destakamendua,
herritarren arreta, salaketak, biktimak eta armen izapideak).

- 📍 **Kuartela (postu lurraldekoa):** C/ Camino de Rubín 1, 33011 Oviedo
  (iturrietan ez da tokiko telefonorik argitaratzen: erabili **062**)
- 🔫 **Arma Esku-hartzea:** C/ Camino de Rubín 1 57, 33011 Oviedo —
- ☎ **062** Guardia Zibilaren larrialdiak (24 ordu) · **900 101 062**
  doako informazio orokorra · **112** larrialdi orokorrak

> ⚠️ **Erabili aurretik beti egiaztatu datua iturrian.** 2026-12-10ean
> kontsultatutako iturriak:
> [Guardia Zibilaren direktorio ofiziala](https://web.guardiacivil.es/es/colaboracion/atencionciudadano_1/directorio-de-telefonos-y-direcciones/COMPANIA-DE-OVIEDO/),
> [Guardia Zibilaren direktorio eta atari ofiziala](https://web.guardiacivil.es/es/colaboracion/atencionciudadano_1/)
> [directorio oficial de la Guardia Civil](https://web.guardiacivil.es/es/colaboracion/atencionciudadano_1/directorio-de-telefonos-y-direcciones/COMPANIA-DE-OVIEDO/),
> Rubín kaleko kuartelarentzat.
> [`datos/contactos.csv`](../datos/contactos.csv) fitxategiko lerro
> bakoitzak bere URLa darama.
>
> 👤 **Ez da inolako izen pertsonalik asmatu:** kontsultatutako iturriek
> ez dute bulego-buruen izenik argitaratzen, eta horregatik
> «erreferentziazko pertsonak» **karguaren arabera** bilatzen dira.
> Izen zehatz bat behar baduzu, eskatu Herritarren Arretan eta zuk zeuk
> gehitu ahal izango duzu CSVra (ikus gida).

> ℹ️ **Guardia Zibila** estatuko indar bat da. Ez nahastu
> **Oviedoko Udal Polizia**arekin ezta Oviedoko **Polizia
> Nazional**arekin: beste indar batzuk dira, beste telefonorekin.

## 🌍 Dokumentazioa hizkuntzaka

| Hizkuntza | README | Gida didaktikoa |
|---|---|---|
| 🇪🇸 Español | [README.es.md](README.es.md) | [guia-didactica-es.md](guia-didactica-es.md) |
| 🇬🇧 English | [README.en.md](README.en.md) | [guia-didactica-en.md](guia-didactica-en.md) |
| 🇪🇺 Euskara | **fitxategi hau** | [guia-didactica-eu.md](guia-didactica-eu.md) |
| 🟦 Asturianu / Bable | [README.ast.md](README.ast.md) | [guia-didactica-ast.md](guia-didactica-ast.md) |

Bi programen interfazea ere lau hizkuntzatan aritzen da:
`--idioma es|en|eu|ast` (datuak —izendapen eta kargu ofizialak—
gaztelaniaz geratzen dira).

## ⚡ Hasiera azkarra (30 segundo)

```bash
# Linux / Java — konpilatu eta probatu (ez du internetik ez Mavenik behar)
cd linux-java && ./compilar.sh
java -jar buscador.jar --buscar rubin
java -jar buscador.jar --listar --tipo persona
java -jar buscador.jar                  # modu interaktiboa

# Windows / .NET — PowerShell edo CMDn, windows-dotnet\ karpetan
compilar-windows.bat                     # edo: dotnet publish -c Release
publish\BuscadorGuardiaCivilOvo.exe --buscar trafico
```

Bilaketa azentu eta maiuskulei axola gabe: `trafico` hitzak «Tráfico»
`--buscar rubin`, `--buscar armas --tipo servicio`,
`--buscar jefatura --tipo persona`, `--buscar 062`.

## ✅ Probak

```bash
./probar-todo.sh        # datuak + Java + .NET (Windowsen: windows-dotnet\ko .bat fitxategiak)
```

## 🔄 Kode ispilu (GitHub ⇄ GitLab)

Kode nagusia **GitHuben** (`BENDER35/paginas-amarillas-guardia-civil-oviedo`)
eta **GitLaben** (`BENDER_5000/paginas-amarillas-guardia-civil-oviedo`)
ispilu automatiko **bidirekzionala**:
GitHub→GitLab GitHub Actions bidez push egitean; GitLab→GitHub GitLab
CIko lanarekin eta GitHub Actionsetik 10 minuturo egiten den
azterketarekin (polling). Arkitektura, beharrezko sekretuak eta
egiaztapena: [MIRROR.md](MIRROR.md).

## 📦 Deskargatzeko prest dagoen bertsioa

`v*` etiketa bakoitzak ZIP bat argitaratzen du GitHub Releases-en,
Javaren `.jar`, Windowseko `.exe`, datuekin eta lau hizkuntzetako
dokumentazioarekin. Etiketarik gabe ere proiektua deskarga dezakezu
*Code → Download ZIP* bidez.

## 📄 Lizentzia

MIT — erabili, kopiatu eta aldatu libreki. Proiektu independente bat
da, Guardia Zibilaren ezta Guardia Zibilaren direktorio ofizialaren menpekoa ez dena.
directorio oficial de la Guardia Civil-eko tokiko datuak ODbL lizentziapean argitaratzen dira:
egiaztatu datua iturrian erabili aurretik.
