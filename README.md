# ScreenAsk

Дэлгэцийн хэсгийг сонгоход Gemini монголоор тайлбарлаж, ажлыг тань хөнгөвчилнө. macOS болон Windows.

## Татах

[Releases](../../releases/latest) → macOS: `ScreenAsk.dmg`, Windows: `ScreenAsk.exe`

## macOS

1. `ScreenAsk.dmg` нээгээд ScreenAsk.app-ыг Applications руу чирнэ.
2. Notarize хийгээгүй: анх right-click → Open, эсвэл System Settings → Privacy & Security → Open Anyway.
3. Antigravity CLI (`agy`) суусан байх ёстой (`~/.local/bin`, `/opt/homebrew/bin` эсвэл `/usr/local/bin`).
4. Menubar → Sign in with Google…
5. Screen Recording, Accessibility зөвшөөрөл өгөөд app-аа дахин нээнэ.

Шаардлага: macOS 14+.

## Windows

1. Antigravity CLI суулгана (PowerShell): `winget install Google.AntigravityCLI`
2. `ScreenAsk.exe` татаж ажиллуулна. Signature-гүй тул SmartScreen гарвал **More info → Run anyway**.
3. Tray icon → Sign in with Google…

Товч: Ctrl+Shift+7 = дэлгэцийн хэсэг сонгох, Ctrl+Shift+8 = сонгосон текст, Shift 2 удаа = бүтэн дэлгэц. Хариултын доор асуулт бичээд Enter = үргэлжлүүлэх.

Шаардлага: Windows 10/11 (64-bit).
