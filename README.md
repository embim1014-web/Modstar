# Blood Orb — Forge 1.20.1

Mod Minecraft Java Edition cho Forge 1.20.1 (Java 17).

## Tính năng
- Thêm item **Quả Cầu Máu** (`bloodorb:blood_orb`).
- Chuột phải để tạo vòng hạt bụi đỏ thẫm và các tia sáng đỏ bay quanh người chơi.
- Có âm thanh kích hoạt và hồi chiêu 3 giây.
- Hiệu ứng chỉ mang tính hình ảnh, không gây sát thương.

## Cách build
1. Cài Java 17 (JDK).
2. Giải nén project.
3. Mở terminal tại thư mục project và chạy:
   - Windows: `gradlew.bat build`
   - Linux/macOS: `./gradlew build`
4. File mod được tạo trong `build/libs/`.

## Cách cài
Chép file `BloodOrb-1.0.0.jar` trong `build/libs/` vào thư mục `mods` của Minecraft Forge 1.20.1.

## Lấy item trong game
Bật cheats hoặc dùng OP:
`/give @p bloodorb:blood_orb`

## Lưu ý
Project cần tải ForgeGradle và thư viện Minecraft từ các kho Maven khi build lần đầu. File ZIP này là mã nguồn project, chưa phải JAR đã biên dịch.
