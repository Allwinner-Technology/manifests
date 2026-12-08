# manifests

## Purpose

Manifest repository shared by all chips. All manifests live on the single
`main` branch, one directory per chip.

## Layout

- `v821/ipc-v821-v1.4-release.xml` — manifest for the v821 repositories
  (open-source view).
- `v821/default.xml` — include wrapper pointing at the current v821 release
  manifest.

Additional chips add their own `<chip>/default.xml` on `main`.

## Usage

```bash
repo init -u http://172.16.7.200:10082/Allwinner-Technology/manifests.git -b main -m v821/default.xml
repo sync
```
