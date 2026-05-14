# locale-ko_kp

## Installation

### 1. Copy files
```bash
sudo cp usr/share/i18n/locales/ko_KP /usr/share/i18n/locales/
sudo cp usr/share/i18n/locales/translit_korean /usr/share/i18n/locales/
```

### 2. Build locale
```bash
sudo localedef -i ko_KP -f UTF-8 ko_KP.UTF-8
```

### 3. Verify
```bash
locale -a | grep ko_KP
```
