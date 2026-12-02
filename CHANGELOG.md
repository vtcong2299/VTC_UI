# Changelog

Tất cả thay đổi đáng chú ý của VTC UI được ghi ở đây.
Định dạng theo [Keep a Changelog](https://keepachangelog.com/vi/1.1.0/),
đánh số theo [Semantic Versioning](https://semver.org/lang/vi/).

## [3.0.0] - 2026-12-02

### Changed
- Bản sao `DOTweenModuleUI` chuyển từ `Vtcong.Core` sang `Vtcong.Core.Tweening`. File dùng cả
  `DG.Tweening` lẫn `Vtcong.Core` không còn lỗi gọi mơ hồ `DOFade`, `DOAnchorPos`... Code trong asmdef
  riêng đang dùng các extension này qua `using Vtcong.Core` cần thêm `using Vtcong.Core.Tweening;`.

### Fixed
- Tắt animation click của UIButton thì OnClick không chạy. Giờ OnClick luôn chạy; có animation và bật
  `waitForOnClickAnimation` thì chờ đúng thời lượng của animation đang dùng (Punch hoặc State).
- `OnInAnimationStart/Finish`, `OnOutAnimationStart/Finish` của BaseUI không bao giờ được gọi. Giờ
  chúng chạy theo sự kiện In/Out của panel. Sự kiện Out dùng thời lượng của Out animation.
- Gọi Show khi panel đang tắt (do `disableWhenHidden` hoặc chưa từng bật) thì nền tối hiện nhưng
  panel không hiện. Show giờ bật lại GameObject trước, và hide @START không ẩn lại panel đã được Show.
- Show/Hide liên tục làm panel chớp sáng hoặc nhảy vị trí. Animation mới đi tiếp từ trạng thái hiện
  tại, và sự kiện của lần Show/Hide bị ngắt không còn chạy muộn.
- Destroy panel đang hiện thì nền tối ở lại. Nền giờ được trả về UI manager.
- Tween hồi về sau punch không chạy khi `timeScale = 0`, nên OnComplete không được gọi lúc pause.
- UIButton tự tạo EventSystem với `StandaloneInputModule`, báo lỗi mỗi frame ở project chỉ dùng
  Input System mới. Giờ dùng `InputSystemUIInputModule` khi project dùng Input System.
- Panel không bật In animation (hoặc Out animation) thì Show (hoặc Hide) không còn bật/tắt nền tối.

## [2.0.3] - 2026-12-02

### Fixed
- Bấm Hide khi không Play làm scale và alpha về 0, bấm Show không hiện lại. Khi không Play, Show / Hide
  giờ chỉ bật / tắt Canvas, không đụng scale, alpha hay nền. Show cũng sửa lại panel đã bị scale 0 /
  alpha 0 do lỗi cũ.
- Canvas bị tắt bởi Hide lúc không Play được bật lại khi vào Play, panel hiện lúc bắt đầu không bị ẩn.
- `using UnityEditor` trong UIElement / UIPanel được bọc `#if UNITY_EDITOR`, không làm hỏng bản build.

## [2.0.2] - 2026-12-02

### Fixed
- Chọn nhiều UIPanel / UIElement / UIButton cùng lúc thì setting của object đầu tiên bị chép sang tất
  cả, dù không sửa gì (các ô tick, ô chọn và màu nền ghi giá trị mỗi lần vẽ inspector). Giờ chỉ ghi
  khi người dùng thật sự đổi; ô màu nền và ô chọn hiện "—" khi các object khác giá trị.
- Sửa animation (In/Out, OnClick, Normal Loop và các nút M/R/S/F) khi chọn nhiều object chỉ đổi object
  đầu tiên. Giờ field vừa sửa được áp cho mọi object đang chọn, các field khác giữ giá trị riêng.
- Nút Get Position / Set Position dùng vị trí của từng object thay vì chép vị trí object đầu tiên.
- Canvas, CanvasGroup, GraphicRaycaster được tự thêm cho mọi object đang chọn, không chỉ object đầu tiên.

## [2.0.1] - 2026-12-02

### Fixed
- Cài bằng git URL vào project chưa có VTC Singleton, Extensions, Event thì các package này được tự
  cài. Trước đây lỗi biên dịch do thiếu phụ thuộc chặn editor nạp lại, nên bộ tự cài không bao giờ
  chạy. Assembly runtime và editor giờ chỉ biên dịch khi đã có đủ ba package đó.

## [2.0.0] - 2026-12-02

### Removed
- Thư mục `Runtime/Scripts/_Orther` (UIAnim, EdgeSlide, ReplaceTMPFont, HighlightPanel,
  HighlightItem, RaycastHole, BackGroundsMask, MaskFixForHighlight). Các component này không còn
  nằm trong package.

## [1.1.0] - 2026-12-02

### Added
- `ReplaceTMPFont`, chuyển từ VTC Core.

### Fixed
- `EdgeSlide` lấy lại vị trí gốc của nút do LayoutGroup xếp khi panel hiện lại, nên không lệch chỗ
  nếu padding hoặc nút anh em đổi trong lúc panel ẩn.

## [1.0.0] - 2026-12-02

### Added
- Tách phần UI và GuideMask từ VTC Core 2.0.0 thành package riêng. Tên assembly
  (`vtcong.ui.runtime`, `vtcong.ui.editor`), namespace, tên class và GUID của script giữ nguyên.
- `EdgeSlide`: dạt nút/icon ra biên màn hình khi panel ẩn, dạt về khi panel hiện.
- `UIAnim` bản mới: thêm FadeIn, SlideIn, Drop, Tada, Flip, Blink.

### Changed
- `vtcong.ui.runtime` không còn tham chiếu `vtcong.core.runtime`.
- Đường dẫn tài nguyên Editor đổi từ `Packages/com.nabagame.ui/Editor` sang
  `Packages/com.vtcong.ui/Editor`.

### Removed
- `UIAnimType.Rubber`, `UIAnimType.MoveX`, `UIAnimType.MoveY`. Prefab đang dùng các kiểu này cần
  chọn lại kiểu anim.
