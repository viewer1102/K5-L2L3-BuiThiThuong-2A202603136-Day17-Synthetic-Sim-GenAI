# Ảnh sinh bằng AI

- **Model và công cụ** — Stable Diffusion v1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`), chạy bằng Diffusers trên Google Colab. Ảnh đầu ra 768×432 px.
- **Số lượng** — Lô ZIP có 25 ảnh, 5 ảnh mỗi nhóm. Giữ cả 25 cho bài QC và so sánh. Bốn frame không có box: hai ảnh mưa nhòe không nhận diện chắc đối tượng (`g2_00.png`, `g2_02.png`) và hai ảnh sương không thấy đối tượng thuộc ba lớp (`g4_00.png`, `g4_04.png`).
- **Nhãn** — [boxes.xml](../ai_images/boxes.xml), 179 box sơ bộ: 74 `person`, 102 `car`, 3 `bus`. Box theo phần nhìn thấy. Người lái xe hai bánh được gán `person`. Các trường hợp ảnh nhòe, xe dính vào nhau hoặc xe có mui khó phân loại ở G5 cần rà thêm.

| Nhóm | Prompt đã dùng | Nhận xét |
|---|---|---|
| G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | Cảnh dân cư khá rõ. Có ảnh trẻ đã đứng hẳn ngoài đường, có ảnh xe trông giống van hơn buýt. `g1_00.png` có dáng người như đang lơ lửng. |
| G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | Mưa đêm và phản chiếu rõ, nhưng lóa và nhòe nhiều. Không xác nhận được người băng qua đủ rõ ở đa số ảnh. Nên bổ sung ảnh có người ngang đường sáng vừa đủ. |
| G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | Ngõ và mặt tiền nhà khá đa dạng. Có nhiều người đi xe hai bánh. Ranh giới giữa người, xe và đồ bên lề đôi khi khó tách. |
| G4 | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | Sương rõ, nhưng hai ảnh không có đối tượng đủ rõ và các ảnh còn lại ít người hoặc xe. |
| G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | Thể hiện mật độ đông. Nhiều ảnh có góc nhìn cao hơn góc dashcam, người và xe chồng nhau, một số hình xe có mui khó xác định loại. |

## So với CARLA

Ảnh AI thêm ngõ nhỏ, mặt tiền và giao thông mang nét đô thị Việt Nam, cùng mức sương và phản chiếu đa dạng hơn. Mức độ bám prompt thay đổi giữa các lần sinh. Ảnh có thể thiếu nhân vật chính hoặc sinh hình dạng khó gán nhất quán. CARLA dễ kiểm soát vị trí tương đối và có mask, visibility theo từng đối tượng. Lô CARLA hiện tại lặp nhiều bố cục buýt chắn ngang, còn lô AI bao phủ thêm bối cảnh nhưng cần QC từng ảnh và từng nhãn trước khi dùng để huấn luyện.
