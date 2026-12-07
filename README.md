# manifests

## Purpose

Manifest repository shared by all chips. All manifests live on the single
`main` branch, one directory per chip.

## Layout

- `v821/default.xml` — manifest for the v821 repositories (open-source view).

Additional chips add their own `<chip>/default.xml` on `main`.

## Usage

```bash
repo init -u http://172.16.7.200:10082/Allwinner-Technology/manifests.git -b main -m v821/default.xml
repo sync
```
