# VTC UI

Khung UI cho uGUI: panel có animation vào/ra bằng DOTween, UI manager có hàng đợi nền mờ và
mask khoét lỗ cho tutorial (GuideMask).

Từ 2.0.0, các component lẻ (UIAnim, EdgeSlide, ReplaceTMPFont, bộ Highlight) không còn nằm trong package.

## Cài đặt

Unity > **Window > Package Manager > + > Add package from git URL**:

```
https://github.com/vtcong2299/VTC_UI.git
```

> **Các package phụ thuộc dưới đây được tự cài**, không cần làm gì thêm:
> [VTC Singleton](https://github.com/vtcong2299/VTC_Singleton),
> [VTC Extensions](https://github.com/vtcong2299/VTC_Extensions),
> [VTC Event](https://github.com/vtcong2299/VTC_Event).
>
> Trong lúc chờ cài, Unity tạm bỏ qua code của VTC UI (không báo lỗi biên dịch); cài xong thì
> package biên dịch đầy đủ. Các package trên phải được cài dưới dạng package (git URL hoặc thư mục
> trong `Packages/`). Nếu chép chúng thẳng vào `Assets/`, thêm `VTC_HAS_SINGLETON`,
> `VTC_HAS_EXTENSIONS`, `VTC_HAS_EVENT` vào **Project Settings > Player > Scripting Define Symbols**.

### Bắt buộc phải có sẵn trong project

| Thư viện | Vì sao | Cài ở đâu |
|---|---|---|
| **uGUI + TextMeshPro** (`com.unity.ugui`) | `Graphic`, `Image`, `Button`, `TMP_Text` | **tự cài** (khai báo trong `package.json`) |
| **Odin Inspector** | `BaseUI` và inspector UI dùng `Sirenix.OdinInspector` | [Asset Store](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041) (trả phí) |
| **DOTween** | Toàn bộ animation dùng `DG.Tweening` | [Asset Store](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676) (bản free đủ dùng) |

Thiếu Odin hoặc DOTween thì package **không biên dịch được**. Các extension tween cho UI
(`DOFade`, `DOAnchorPos`...) dùng bản `Vtcong.Core.Tweening.DOTweenModuleUI` đi kèm package, vì assembly
của package không thấy được module DOTween nằm trong `Assets/Plugins`. Bản này nằm ở namespace riêng nên
file dùng cả `DG.Tweening` lẫn `Vtcong.Core` không bị gọi mơ hồ. Code nằm trong một asmdef riêng (không
thấy module DOTween gốc) muốn dùng các extension này thì thêm `using Vtcong.Core.Tweening;`.

## Cập nhật

Mỗi lần mở Unity Editor, package kiểm tra tất cả các package `com.vtcong.*` đang cài qua git URL.
Có bản mới hơn trên GitHub thì hiện hộp thoại: **Cập nhật**, **Để sau** hoặc **Bỏ qua bản này**.
Cài bằng git URL **không gắn tag** để nút Update của Package Manager lấy được bản mới.

## Nội dung

| Kiểu | Việc |
|---|---|
| `BaseUI` | Lớp cha của panel: `Show` / `Hide`, callback khi animation vào/ra bắt đầu và kết thúc |
| `UIPanel`, `UIElement`, `UIButton`, `UIAnimator` | Animation vào/ra, punch, loop; dữ liệu trong `AnimData`, `PunchData`, `LoopData` |
| `UIManagerSingleton<T>`, `UIBackground` | Lớp cha cho UI manager, kèm hàng đợi nền mờ |
| `GuideMask` | Mask khoét lỗ cho tutorial (namespace `Vtcong.Tutorial`) |

Tạo panel: chuột phải vào Canvas > **UI > UIPanel**.
