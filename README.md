# ProjectorMirrorService 0.5

Wersja usługowa. Aktywność tylko prosi o zgodę na USB i MediaProjection, a właściwa praca dzieje się w Foreground Service.

## Parametry

- USB Accessory: `Mirroring / gan mirroring / 1.0`
- VirtualDisplay: 800x480
- H.264 AVC, 30 fps, 1.2 Mbps
- heartbeat: odpowiada `00 00 00 00` na `00 00 00 00`
- bez audio

## Budowanie

Wrzuć zawartość projektu do root repozytorium GitHub.

`Actions → Build debug APK → Run workflow`

Artefakt: `ProjectorMirrorService-v05-debug-apk`

## Log

```bash
adb pull /sdcard/Android/data/pl.test1.projectormirrorservice/files/projector_mirror_service_log.txt
```

## Test

1. Zatrzymaj stare aplikacje testowe i oryginalne `Mirroring`.
2. Podłącz projektor.
3. Uruchom `Projector Mirror Service`.
4. Kliknij `Wykryj USB`.
5. Kliknij `Zgoda USB`, jeśli potrzebna.
6. Kliknij `START ekran`.
7. Zaakceptuj systemowe udostępnianie ekranu.
8. Jeśli UI zniknie, usługa powinna dalej zapisywać log do pliku.
