# 7 Days Challenge - Learn C++, OOP, Socket-Client, MultiThreading, QT GUI library

## Day #1: Kiến thức lập trình hướng đối tượng.

Trong lập trình hướng đối tượng(OOP) có 4 tính chất là : Tính trừu tượng, bao đóng, kế thừa và đa hình. Cụ thể:

###**1.1. Tính trừu tượng** 

Việc bạn mô hình hóa thông tin của 1 sinh viên dưới dạng 1 lớp (class) chính là thể hiện tính trừu tượng.

```c++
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

###**1.2. Tính bao đóng :** 

Chỉ bên trong lớp mới có quyền truy cập trực tiếp các thông tin private của lớp đó, bên ngoài lớp phải truy cập thông qua Property (public)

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

###**1.3. Tính kế thừa** 

Đặc tính này cho phép một đối tượng có thể có sẵn các đặc tính mà đối tượng khác đã có thông qua kế thừa. Điều này cho phép các đối tượng chia sẻ hay mở rộng các đặc tính sẵn có mà không phải tiến hành định nghĩa lại. Xem ví dụ dưới đây:

```c
#include <iostream>
using namespace std;

class Mother
{
 public:
  Mother() {};
  void sayHi() {
   cout << "Hi";
  }
};

class Daughter: public Mother
{
 public:
  Daughter() {};
};

int main() {
  Daughter d;
  d.sayHi();
}
//Outputs "Hi"
```

###**1.4. Tính đa hình** 

Từ **polymorphism** trong tiếng Anh là "having many forms", dịch là "có nhiều hình thức".
Thông thường, đa hình xảy ra khi có sự phân cấp của các lớp, có liên quan đến tính thừa kế.

Đơn giản, đa hình có nghĩa là một chức năng có thể có một số cách thực hiện khác nhau. Thí dụ khi định nghĩa hai đối tượng “hinh_vuong” và “hinh_tron” thì có một phương thức chung là “chu_vi”. Khi gọi phương thức này thì nếu đối tượng là “hinh_vuong” nó sẽ tính theo công thức khác với khi đối tượng là “hinh_tron”.

Ví dụ: Chúng ta đang code một game, có các loại quân địch (enemies) : monsters, ninjas, etc. Tất cả các enemies đều có một chức năng (function) chung: **attack** (tấn công). Tuy nhiên mỗi loại kẻ địch tấn công một kiểu khách nhau. Trong vị dụ này, đa hình **(polymorphism)** cho phép gọi function attack() trên nhiều đối tượng khác nhau, kết quả của việc gọi function này cũng khác nhau. 

*Đầu tiên, tạo Enemy class.*

Class Enemy có phương thức public setAttackPower, với biến integer protected attackPower.

```c
class Enemy {
 protected: 
  int attackPower;
 public:
  void setAttackPower(int a){
   attackPower = a;
  }
};
```

*Tiếp theo, tạo 2 loại enemies khác là:* **Ninjas** và **Monsters**

Ở đây, phương thức **attack** được thực hiện khác nhau ở 2 class con.

```c
class Ninja: public Enemy {
 public:
  void attack() {
   cout << "Ninja! - "<<attackPower<<endl;
  }
};

class Monster: public Enemy {
 public:
  void attack() {
   cout << "Monster! - "<<attackPower<<endl;
  }
};
```

*Chạy thử trong main ()*

```c
int main() {
  Ninja n;
  Monster m;
  Enemy *e1 = &n;
  Enemy *e2 = &m;

 e1->setAttackPower(20);
 e2->setAttackPower(80);

 n.attack();
 m.attack();
}

/* Output:
Ninja! - 20
Monster! - 80
*/
```

**- Học C++ trên solo learn: https://www.sololearn.com/Profile/813886**

**- Học C++ trên Tutorial Point: [Tiếng anh](https://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm) hoặc [Tiếng Việt](http://vietjack.com/cplusplus/lop_va_doi_tuong_trong_cplusplus.jsp)**


***


## Day #2: Đa luồng - Multithreading trong C++

Đa luồng (Multithreading) là một form chuyên dụng của đa nhiệm (multitasking) và một đa nhiệm là tính năng cho phép máy tính của bạn chạy hai hoặc nhiều chương trình đồng thời. Nói chung, có hai kiểu đa nhiệm là: process-based và thread-based tương ứng: dựa trên tiến trình và dựa trên luồng. 

Phần này chúng ta sẽ nói về multithreading trên linux qua **pthread**. Sử dụng **pthead** để tạo xây dựng ứng dụng chat nhiều người dùng.

###**2.1. Hàm pthread** 

Dựa theo chức năng mà các API của pthread được chia làm 4 loại:

**– Thread management:** Là các hàm sử dụng để tạo, hủy, detached, join thread cũng như set/get các thuộc tính của thread nữa.

**– Mutexes:** Là các hàm sử dụng để tạo, hủy, unlocking, locking mutex (“mutual exclusion” : vùng tranh chấp), cũng như set/get các thuộc tính của mutex.

**– Condition variables:** Là các hàm để tạo, hủy, đợi hoặc phát tín hiệu dựa trên giá trị của một biến cụ thể.

**– Synchronization:** Là các hàm dùng để quản lý việc read/write lock và barriers.
Nhưng hàm thuộc cùng 1 loại API ở trên sẽ có tên tương tự nhau.

Ví dụ: pthread_create_xXX, pthread_join; pthread_mutex_XXX, pthread_cond_XXX etc

###**2.2. Cách tạo thread**

Để tạo thread sử dụng pthread, rất đơn giản, ta gọi hàm pthread_create ở bất kì đâu ta muốn gọi.

Ví dụ nguyên mẫu: [Nguồn: POSIX Programmer's Manual ](https://computing.llnl.gov/tutorials/pthreads/man/pthread_create.txt)

```c
#include <pthread.h>

       int pthread_create(pthread_t *restrict thread,
              const pthread_attr_t *restrict attr,
              void *(*start_routine)(void*), void *restrict arg);
```

Phân tích: 

`p_thread_t thread` : Một giá trị được sử dụng như một định danh cho *thread* mới được tạo ra, nó sẽ được hàm này trả về, chúng ta không cần tạo trước giá trị, ta chỉ cần truyển *con trỏ* của một biến kiểu `p_thread_t` là đủ. Giá trị của biến truyển vào sẽ được thay đổi bên trong hàm tạo. Từ sau đó, ta sẽ sử dụng nó cho các hàm khác với thread nếu cần.

`p_thread_attr_t attr` : Một giá trị được sử dụng để thiết lập một số thuộc tính của thread mới được tạo. Tuy nhiên, nếu không có yêu cầu gì đặc biệt. Ta cứ sử dụng một con trỏ `NULL` để truyển vào, khi đó *thread* mới được tạo sẽ có các thuộc tính mặc định và chạy được.

**`void (start_routine)(void*)`** : Hàm xử lý. Đây chính là hàm được chạy trong *thread* ta sẽ tạo. Hàm này được chạy ngay sau khi kết thúc hàm tạo.

`void *arg` : Chính là tham số sẽ được truyền vào hàm khi *thread* khởi tạo và chạy hàm đó.

**Chú ý**: Thread sẽ được chạy ngay sau khi kết thúc tạo hàm.

*Ví dụ:* Tạo *thread* chạy hàm `InLoiChao`, truyền vào tham số `i`:

```c
rc = pthread_create(&threads[i], NULL, 
                          InLoiChao, (int *)i);
```

Ví dụ đầy đủ: Nguồn: [Vietjack - Đa luồng trong C++](http://vietjack.com/cplusplus/da_luong_multithread_trong_cplusplus.jsp)

```c
#include <iostream>
#include <cstdlib>
#include <pthread.h>

using namespace std;

#define SO_THREAD     4

void *InLoiChao(void *threadid)
{
   
   cout << "Hello World! Thread ID la " << threadid << endl;
   pthread_exit(NULL);
}

int main ()
{
   pthread_t threads[SO_THREAD];
   int rc;
   int i;
   for( i=0; i < SO_THREAD; i++ ){
      cout << "\nmain() : dang tao thread! " << i << endl;
      rc = pthread_create(&threads[i], NULL, 
                          InLoiChao, (int *)i);
      if (rc){
         cout << "\nError: Khong the tao thread!" << rc << endl;
         exit(-1);
      }
   }
   pthread_exit(NULL);
}

```
- Đọc tài liệu về multithreading
- Dựng cấu trúc app:
    - Server: quản lý các rooms
    - Client joint vào room và chát trên đó
    - Gửi file: ——
- Viết demo 1 app multitheading
- Học hết các bài trên sololearn

Day #3: 15/02 
- Hoàn thiện cấu trúc app và các tài liệu: Mô hình, module
- Tạo project git
- code server
- demo gửi nhận tin trên console
    - Thực tế: Học hết sololearn và đã nhận chứng chỉ ngày 15/2

Day #4: 16/02
- Gửi file, nhận file
- Code giao diện app
    - Thực tế: Tìm được code chat multi client and multithread
    - Đọc hiểu code, code lại cho đúng
    - Xác định hướng: Code giao diện base trên đống code này: Ngày mai sẽ code giao diện!

Day #5: 17/02
- Code giao diện: đọc tài liệu trên http://doc.qt.io/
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
