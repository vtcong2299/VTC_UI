# VTC UI

Khung UI cho uGUI: panel có animation vào/ra bằng DOTween, UI manager có hàng đợi nền mờ,
anim lặp cho nút/icon (UIAnim), anim dạt nút ra biên màn hình (EdgeSlide), mask khoét lỗ cho
tutorial (GuideMask) và bộ highlight.

## Cài đặt

Unity > **Window > Package Manager > + > Add package from git URL**:

```
https://github.com/vtcong2299/VTC_UI.git
```

> **Các package phụ thuộc dưới đây được tự cài**, không cần làm gì thêm:
> [VTC Singleton](https://github.com/vtcong2299/VTC_Singleton),
> [VTC Extensions](https://github.com/vtcong2299/VTC_Extensions),
> [VTC Event](https://github.com/vtcong2299/VTC_Event).

### Bắt buộc phải có sẵn trong project

| Thư viện | Vì sao | Cài ở đâu |
|---|---|---|
| **uGUI + TextMeshPro** (`com.unity.ugui`) | `Graphic`, `Image`, `Button`, `TMP_Text` | **tự cài** (khai báo trong `package.json`) |
| **Odin Inspector** | Inspector của UIAnim, EdgeSlide, BaseUI dùng `Sirenix.OdinInspector` | [Asset Store](https://assetstore.unity.com/packages/tools/utilities/odin-inspector-and-serializer-89041) (trả phí) |
| **DOTween** | Toàn bộ animation dùng `DG.Tweening` | [Asset Store](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676) (bản free đủ dùng) |

Thiếu Odin hoặc DOTween thì package **không biên dịch được**. Các extension tween cho UI
(`DOFade`, `DOAnchorPos`...) dùng bản `Vtcong.Core.DOTweenModuleUI` đi kèm package, vì assembly
của package không thấy được module DOTween nằm trong `Assets/Plugins`.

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
| `UIAnim` | Anim lặp hoặc phát một lần cho nút/icon (Scale, Pulse, Bounce, Shake, Float, Spin, Move, FadeIn, Tada, Flip, Blink...) |
| `EdgeSlide` | Dạt nút/icon ra 4 biên khi panel ẩn và dạt về chỗ cũ khi panel hiện |
| `GuideMask` | Mask khoét lỗ cho tutorial (namespace `Vtcong.Tutorial`) |
| `ReplaceTMPFont` | Nút Odin đổi mọi TMP_Text trong scene đang dùng `oldFont` sang `newFont` |
| `HighlightPanel`, `HighlightItem`, `RaycastHole`, `BackGroundsMask`, `MaskFixForHighlight` | Làm nổi một phần tử UI và chặn click phần còn lại |

Tạo panel: chuột phải vào Canvas > **UI > UIPanel**.

## EdgeSlide

Gắn lên panel hoặc con của panel. Component tự tìm `BaseUI` cha và nghe animation vào/ra của
`UIPanel`. Kéo các `RectTransform` vào 4 nhóm `top`, `bot`, `left`, `right`. Trong một nhóm các
phần tử dạt lần lượt (cách nhau `stagger`), các nhóm chạy song song.

`UIPanel` tắt Canvas sau `outAnimations.TotalDuration`, anim dạt dài hơn thì bị cắt. Muốn dạt đủ
thì đóng panel bằng `EdgeSlide.HidePanel()` (dạt xong mới Hide) thay vì gọi `Hide()` trực tiếp.

```csharp
edgeSlide.Hide(onHidden: () => Debug.Log("đã dạt ra"));
edgeSlide.Show();
edgeSlide.HidePanel();
```

## UIAnim

Gắn lên `RectTransform`, chọn kiểu anim trên Inspector. Tự chạy khi bật, hoặc gọi tay:

```csharp
uiAnim.Play();
uiAnim.Stop();
```

Giá trị số của `UIAnimType` được lưu trong prefab: chỉ thêm kiểu mới ở cuối, không đánh lại số.
