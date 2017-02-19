### Day #1: 13/02

**4 tính chất cơ bản của lập trình hướng đối tượng:**

Trong lập trình hướng đối tượng(OOP) có 4 tính chất là : Tính trừu tượng, bao đóng, kế thừa và đa hình. Cụ thể:

**1. Tính trừu tượng:** Việc bạn mô hình hóa thông tin của 1 sinh viên dưới dạng 1 lớp (class) chính là thể hiện tính trừu tượng.

```c
#include <iostream>
#include <string>
using namespace std;

class Student {
  public:
    string name;
};

int main() {
  Student myObj;
  myObj.name = "Tuan";
  cout << myObj.name;
  return 0;
}

```

**2. Tính giấu kín :** Chỉ bên trong lớp mới có quyền truy cập trực tiếp các thông tin private của lớp đó, bên ngoài lớp phải truy cập thông qua Property (public)

```c
#include <iostream>
#include <string>
using namespace std;

class myClass {
  public:
    void setName(string x) {
      name = x;
    }
  private:
    string name;
};

int main() {
  myClass myObj;
  myObj.setName("John");

  return 0;
}
```

- Học C++ trên solo learn: https://www.sololearn.com/Profile/813886

- Đọc tài liệu về Socket
Day #2: 14/02
- Đọc tài liệu về multi theading
- Dựng cấu trúc app:
    - Server: quản lý các rooms
    - Client joint vào room và chát trên đó
    - Gửi file: ——
- Viết demo 1 app multitheading
- Học hết các bài trên sololearn
Day #3: 15/02 
- Hoàn thiện cấu trúc app và các tài liệu: Mô hình, module, thiết kế database
- Tạo project git
- code server
- demo gửi nhận tin trên console
    - Thực tế: Học hết sololearn và đã nhận chứng chỉ ngày 15/2
￼



Day #4: 16/02
- Gửi file, nhận file
- Code giao diện app
    - Thực tế: Tìm được code chat multi client and multithread
    - Đọc hiểu code, code lại cho đúng
    - Xác định hướng: Code giao diện base trên đống code này: Ngày mai sẽ code giao diện!
Day #5: 17/02
- Code giao diện
- Chạy demo
    - Thực tế:
        -  Giao diện đã kết nối thành công với server
        - Tìm hiểu make file: Cái này có thể cho vào báo cáo.
        - Cho vào báo cáo phần các ví dụ thread
Day #6: 18/02
- Test, tinh chỉnh, viết tài liệu
    - Làm phần gửi file
    - Kết nối với qt để chát được.
Day #7: 19/02
- Dự trữ
- Test, hoàn thiện tài liệu
Day #8: 20/02 :Submit, push code, viết tài liệu trên git.
