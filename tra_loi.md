1. Số dòng (đo theo giá trị `y` của từng mục trong DevTools):
- Ở 390 px:
  - Danh sách điều hướng (`.site-nav ul`): 2 dòng (3 liên kết ở dòng đầu, 1 liên kết ở dòng thứ hai).
  - Danh sách nhãn (`.variety-list`): 7 dòng (2 nhãn ở dòng đầu, 6 nhãn còn lại mỗi nhãn một dòng).
- Ở 1280 px:
  - Danh sách điều hướng (`.site-nav ul`): 1 dòng (cả 4 liên kết).
  - Danh sách nhãn (`.variety-list`): 2 dòng (6 nhãn ở dòng đầu, 2 nhãn ở dòng thứ hai).

2. Vì `.variety-list` ban đầu chỉ bật `display: flex` mà chưa có `flex-wrap: wrap` (mặc định là `nowrap`), cả tám nhãn bị ép nằm trên một hàng ngang khiến tổng chiều rộng tối thiểu của chúng vượt quá chiều rộng màn hình hẹp và làm trang bị cuộn ngang.