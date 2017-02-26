# 7 Days Challenge - Learn C++, OOP, Socket-Client, MultiThreading, QT GUI library

## Day #1: Kiến thức lập trình hướng đối tượng.

Trong lập trình hướng đối tượng(OOP) có 4 tính chất là : Tính trừu tượng, bao đóng, kế thừa và đa hình. Cụ thể:

###**1.1. Tính trừu tượng** 

Việc bạn mô hình hóa thông tin của 1 sinh viên dưới dạng 1 lớp (class) chính là thể hiện tính trừu tượng.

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

Để tạo `thread` sử dụng **`pthread`**, rất đơn giản, ta gọi hàm `pthread_create` ở bất kì đâu ta muốn gọi.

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
   // Stop thread
   pthread_exit(NULL);
}

```

Ở đây, chúng ta có thể dừng `thread` bằng `pthread_exit(NULL);`

###**2.3. Cơ chế trao đổi dữ liệu và đồng bộ**

Hiểu đơn giản là giống như, mỗi người thực hiên một việc, nhưng nó có liên quan đến nhau. Người này thực hiện đến một số bước cần kết quả của người kia. Cần gọi điện, hay gửi mail hay gì đó để báo cho nhau biết.
**Thread** cũng như thế, cái trao đổi ở đây là dữ liệu.

####**2.3.1. Mutex là gì?**

Mutex - Mutual Exclusion: (tiếng việt là: Loại trừ lẫn nhau) Trong môn hệ điều hành thì thuật ngữ này chỉ một kỹ thuật tránh `Deadlock`. (Mutual Exclusion đảm bảo với mỗi tài nguyên, chỉ có một process sử dụng tại một thời điểm.)

Tương tự, `Mutex` trong `Multithreading` được sử dụng khi có nhiều thread cùng ghi vào một vùng địa chỉ. Dưới đây là các hàm mà `pthread` cung cấp để sử dụng `mutex`.

####**2.3.2. Tạo, hủy mutex**

*Hàm tạo:*

```c
int pthread_mutex_init(pthread_mutex_t *restrict mutex,
    const pthread_mutexattr_t *restrict attr);
```

Ta thấy tham số ở đây là địa chỉ biến ta sử dụng làm `mutex` và `attr`. Nếu `attr` là `NULL` thì `mutex` sẽ được khởi tạo với thuộc tính mặc định.

Ví dụ hàm khởi tạo `InitMutex()` trong ứng dụng:

```c
int MyThread::InitMutex() {
 
  if(pthread_mutex_init(&MyThread::mutex, NULL) < 0) {
    cerr << "Error while initializing mutex" << endl;
    return -1;
  }
  else {
    cout << "Mutex initialized." << endl;
    cout << "Waiting for client..." << endl;
    return 0;
  }
}
```

*Hàm hủy:*

```c
int pthread_mutex_destroy(pthread_mutex_t *mutex);
```

Tham số là địa chỉ của 1 biến mutex mà ta đã init trước đó.

####**2.3.2. Sử dụng mutex**

*Hàm lock:*

```c
int pthread_mutex_lock(pthread_mutex_t *mutex);
```

Hàm sẽ lock mutex được truyền trong tham số `pthread_mutex_t *mutex`. Nếu mutex nó định lock đang ở trạng thái bị lock rồi thì nó sẽ đợi đến khi mutex này được gỡ lock.

*Hàm unlock:*

```c
int pthread_mutex_unlock(pthread_mutex_t *mutex);
```

Hàm này thực hiện gỡ lock cho một mutex mà nó đã lock. Nếu có thread nào đang bị block vì cố gắng lock mutex này, thì một trong số đó sẽ có quyền lock mutex đó.

Ta thấy rằng, hàm lock ở trên sẽ block nếu như mutex đang ở trạng thái lock. Nếu ta không muốn bị block mà muốn chuyển qua xử lý tiếp theo thì sao?

Hàm dưới đây là giải pháp.

*Hàm trylock:*

```c
int pthread_mutex_trylock(pthread_mutex_t *mutex);
```

Hàm này có nhiệm vụ chính giống hàm Lock nhưng chỉ khác 1 điểm là nếu mutex đó đang bị lock thì nó sẽ trả về ngay mà không đợi đến khi mutex đó được unlock nữa.

*Ví dụ thực tế trong Ứng dụng chat MultiThreading:*

```c
/*
    LockMutex():
		Blocks until mutex becomes available
*/
int MyThread::LockMutex(const char *identifier) {
  cout << identifier << " is trying to acquire the lock..." << endl;
  if(pthread_mutex_lock(&MyThread::mutex) == 0) {
    cout << identifier << " acquired the lock!" << endl;
    return 0;
  }
  else {
   cerr << "Error while " << identifier << " was trying to acquire the lock" << endl;
   return -1;
  }
}
/*
    UnlockMutex():
*/
int MyThread::UnlockMutex(const char *identifier) {
  cout << identifier << " is trying to release the lock..." << endl;
  if(pthread_mutex_unlock(&MyThread::mutex) == 0) {
    cout << identifier << " released the lock!" << endl;
    return 0;
  }
  else {
   cerr << "Error while " << identifier << " was trying to release the lock" << endl;
   return -1;
  }
}
```

***


## Day #3: Socket trong C++

###**3.1. Mô hình client/server**

####**3.1.1. Giới thiệu**

**`Client - Server`** Là mô hình phổ biến cho giao tiếp giữa 2 tiến trình/2 máy, trong đó, tiến trình client kết nối đến tiến trình server để yêu cầu trao đổi dữ liệu.

- Client cần biết về sự tồn tại và địa chỉ của tiến trình server, nhưng server không cần biết về sự tồn tại và địa chỉ của client cho đến khi kết nối được thiết lập.

- Mỗi khi kết nối được thiết lập, cả 2 bên đều có thể trao đổi (gửi và nhận dữ liệu).

- Để thiết lập một kết nối cho cả 2 phía, cần xây dựng một **`socket`**. Có thể hiểu socket như một điểm đầu cuối của kênh kết nối giữa 2 tiến trình. (Giống như là thực hiện một kết nối giữa 2 người trong một cuộc gọi điện thoại)

- Các hệ thống (linux, windows) đều cung cấp các hàm hệ thống để thực hiện thiết lập một **`socket`**.

####**3.1.2. Các khái niệm trong Socket**

Dưới đây là các khái niêm then chốt (key concepts):

**a. Socket là gì?**

*- Socket* là một cổng logic mà một chương trình sử dụng để kết nối với một chương trình khác chạy trên một máy tính khác trên Internet. Chương trình mạng có thể sử dụng nhiều `Socket` cùng một lúc, nhờ đó nhiều chương trình có thể sử dụng Internet cùng một lúc. Chi tiết về các loại `socket` ở phần tiếp theo.

**b. Port là gì?**

*– Port* xác định duy nhất một quá trình (process) trên một máy trong mạng. Hay nói cách khác là cách mà phân biệt giữa các ứng dụng.

VD: Khi máy bạn chạy nhiều ứng dụng mạng như Yahoo,Firefox, game online… .Ví dụ chương Yahoo sử dụng ( port 5150 hay 5050)  thì khi ai đó gửi tin nhắn đến cho bạn, lúc tin nhắn đến máy bạn nó sẽ dựa vào port để nhận biết đó là chương trình Yahoo ( port 5150) chứ ko pải là chương trình khác. Sau đó thông tin sẽ đc xử lý và hiễn thị tin nhắn lên.

*– Một TCP/IP Socket* gồm một địa chỉ IP kết hợp với một port, giúp xác định duy nhất một tiến trình (process ) trên mạng. Hay nói cách khác Luồng thông tin trên mạng dựa vào IP là để xác định máy một máy trên mạng còn port xác định 1 tiến trình trên 1 máy.

**c. Ứng dụng Client – Server là gì?**

– Trước tới giờ, các bạn lập trình với mục đích là tạo ra được một ứng dụng. Nhưng ứng dụng đó chỉ hoạt động độc lập 1 mình riêng lẽ. Mục tiêu lập trình mạng sẽ đưa ra những ứng dụng dạng Client – Server. Tức là sẽ có 2 loại ứng dụng chính đó là Client và Server.

– Quy trình hoạt động của ứng dụng Server – Client như sau: Server có nhiệm vụ của là lắng nghe, chờ đợi kết nối từ Client trên địa chỉ IP của mình với PORT được quy định sẵn. Khi client gởi dữ liệu tới Server thì nó phải giải quyết một công việc là nhận dữ liệu đó -> xử lý -> trả kết quả lại cho Client.

– Client là ứng dụng được phục vụ, nó chỉ gởi truy vấn và chờ đợi kết quả từ Server

###**3.2. Các loại socket**

Có 2 loại socket được sử dụng rộng rãi là: **`stream sockets`** và **`datagram sockets`**.

**- Stream sockets:** Dựa trên giao thức TCP (Tranmission Control Protocol), là giao thức hướng luồng (stream oriented). Việc truyền dữ liệu chỉ thực hiện giữa 2 tiến trình đã thiết lập kết nối. Giao thức này đảm bảo dữ liệu được truyền đến nơi nhận một cách đáng tin cậy, đúng thứ tự nhờ vào cơ chế quản lý luồng lưu thông trên mạng và cơ chế chống tắc nghẽn.

**- Datagram sockets:** Dựa trên giao thức UDP (User Datagram Protocol), là giao thức hướng thông điệp (message oriented). Việc truyền dữ liệu không yêu cầu có sự thiết lập kết nối giữa tiến quá trình. Ngược lại với giao thức TCP thì dữ liệu được truyền theo giao thức UDP không được tin cậy, có thế không đúng trình tự và lặp lại. Tuy nhiên vì nó không yêu cầu thiết lập kết nối không phải có những cơ chế phức tạp nên tốc độ nhanh, ứng dụng cho các ứng dụng truyền dữ liệu nhanh như chat, game…..

###**3.3. Lập trình Socket trên C++** 

Mô hình lập trình socket TCP giữa 2 tiến trình client và server như sau:

![](https://sites.google.com/site/embedded247/_/rsrc/1346224832484/npcourse/lap-trinh-c-socket/sockttcp.jpg)

**- Các bước thiết lập một socket phía client gồm:**

1. Tạo một socket bằng hàm `socket()`

    ```c
    int socket(int domain, int type, int protocol);
    ```

	Trong đó:

	– `domain (af)`: họ địa chỉ, thường sử dụng là AF_INET: Internet address
	
	– `type` : Kiểu socket (`SOCK_STREAM`, `SOCK_DGRAM`)
	
	– `protocol` : giao thức được dùng, default = 0

1. Kết nối socket đến địa chỉ của server bằng hàm `connect()`

    ```c
	int connect(int sockfd, struct sockaddr *serv_addr, int addrlen);
	```
	
	Trong đó:
	
	- `sockfd` là socket file descriptor, kiểu `int`, là kết quả trả về từ hàm `socket()`
	
	- `serv_addr` là struct sockaddr chứa port và IP address đích 

	- `addrlen` = sizeof(struct sockaddr).

1. Gửi và nhận dữ liệu: Có một số cách khác nhau, đơn giản nhất là sử dụng các hàm `read()` và `write()` 

	```c
	int read(int sockfd, const void *buf, int len);
	int write(int sockfd, const void *buf, int len);
	```

	```c
	int send(int sockfd, const void *msg, int len, int flags);
	int recv(int sockfd, void *buf, int len, unsigned int flags);
	```

1. Đóng kết nối bằng hàm `close()`

	```c
	close(int sockfd);
	```

**- Các bước thiết lập một socket phía server gồm:**

1. Tạo một socket bằng hàm `socket()`

	Trong đó:

	– `domain (af)`: họ địa chỉ, thường sử dụng là AF_INET: Internet address
	
	– `type` : Kiểu socket (`SOCK_STREAM`, `SOCK_DGRAM`)
	
	– `protocol` : giao thức được dùng, default = 0


1. Gắn `(bind)` socket đến địa chỉ của `server` sử dụng hàm `bind()`. Đối với server trên internet địa chỉ bao gồm địa chỉ ip của máy host + số hiệu cổng dịch vụ (port number)

	```c
	int bind(int sockfd, struct sockaddr *my_addr, int addrlen);
	```

	Trong đó:

	– `sockfd`: là socket file descriptor trả về từ hàm socket
	
	– `my_addr` : một con trỏ tới `struct sockaddr` (chứa: address, port and IP address ...)
	
	– `addrlen` = `sizeof(struct sockaddr)`.

1. Lắng nghe (listen) các kết nối đến từ clients sử dụng hàm `listen()`
	
	```c
	int listen(int sockfd, int backlog);
	```
	
	Trong đó:
	
	- `sockfd` là socket file descriptor.
	
	- `backlog` là số kết nối cho phép của hàng đợi. Các yêu cầu connect của đối tác sẽ được lưu trong `queue` cho tới khi được accept

1. Chấp nhận các kết nối sử dụng hàm `accept()`. Hàm này sẽ dừng (block) cho đến khi nhận được một client kết nối đến.

	```c
	int accept(int sockfd, void *addr, int *addrlen);
	```

	Trong đó:
	
	- `sockfd` là socket file descriptor.
	
	- `addr` là pointer trỏ tới `sockaddr_in`. Xác định ai kết nối tới, kết nối từ port nào. 

	- `addrlen` là biến `int` = `sizeof(struct sockaddr_in)`

1. Gửi và nhận dữ liệu với `client (hàm read(), write())`, tương tự như ở client.

1. Đóng kết nối bằng hàm `close()` tương tự như ở client.

**Code ví dụ:** https://github.com/tuan1192/Socket

###**3.4. Cơ chế select() trong socket** 

Khi lập trình server sử dụng `socket` chúng ta sẽ gặp nhiều trường phải phải xử lý nhiều kết nối đồng thời, server phải phục vụ được nhiều client cùng một thời điểm.

Có nhiều cách để làm xử lý nhiều kết nối đến server cùng lúc. Trên Linux, điều này có thể được thực hiện theo nhiều cách khác nhau như forking, threading, select, poll, epoll..

**Tài liệu về [select, poll, epoll](https://www.ulduzsoft.com/2014/01/select-poll-epoll-practical-difference-for-system-architects/)**

**Ví dụ sử dụng select() trong C**

 Mỗi client kết nối đến server, nếu được chấp nhận thì server sẽ tạo ra một socket để giao tiếp với client đó đến khi 1 trong 2 bên đóng.

Ta đã biết đến forking server (mỗi khi chấp nhận một connect thì tạo 1 process để xử lý nó), hoặc interactive server (liên tục kiểm tra xem có kết nối không.)

Ở đây ta dùng `select()`, nó sẽ nhìn (watch) trên nhiều file desciptor, (socket cũng là 1 loại file descriptor) để xem có sự kiện nào xảy ra không?

Có 3 loại sự kiện trên 1 file desciptor mà ta có xem xét là : `ready to read`, `ready to write`, `exception`. Ở đây, ta chỉ quan tâm đến `ready to read`, sự kiện có 1 kết nối đến server coi như là một sự kiện ready to read trên server Socket. Ta cần có 1 tập chứa các socket: `struct sockaddr_in clientAddress;`

Chi tiết:

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <string.h>
#include <stdlib.h>
#include <stdio.h>

int main()
{
    // Tao server socket
    int serverSocket =  socket(PF_INET,SOCK_STREAM,0);
    if (serverSocket == -1)
    {
        perror("CREATE SOCKET");
        exit(0);
    }
    // Set reuse option
    int i = 1;
    int check = setsockopt(serverSocket,SOL_SOCKET,SO_REUSEADDR,&i,sizeof(int));
    if (check == -1)
    {
        perror("Set reuse");
    }
    // Binding to a address
    struct sockaddr_in serverAddress;
    serverAddress.sin_family = AF_INET;
    serverAddress.sin_port = htons(5000);
    serverAddress.sin_addr.s_addr = INADDR_ANY;
    // Neu chay trong mang thi phai dung :
    // serverAddress.sin_addr.s_addr = inet_addr(address);
    socklen_t len = sizeof(struct sockaddr_in);
    check = bind(serverSocket,(struct sockaddr*)&serverAddress,len);
    if (check == -1)
        {
            perror("BIND");
            exit(0);
        }
    //Gio ta cho server lang nghe ket noi
    check = listen(serverSocket,10);
    if (check == -1)
    {
     perror("Listen");
     exit(1);
    }

    struct sockaddr_in clientAddress;
    len = sizeof(struct sockaddr_in);
    fd_set readfds;
    fd_set masterfds; // tập readfds để check các socket, 1 tập để lưu lại nhưng thay đổi của tập readfds.
    FD_ZERO(&masterfds);
    FD_ZERO(&readfds);
    FD_SET(serverSocket,&masterfds); // add serverSock vào tập masterfds.
    int max_fd = serverSocket; 
    struct timeval timeout;
    timeout.tv_sec = 90; // Server sẽ lắng nghe trong 90s, nếu tham số timeout = NULL thì select sẽ chạy mãi.
    timeout.tv_usec = 0;
    int n_select;
    do
    {
        memcpy(&readfds,&masterfds,sizeof(masterfds)); // Copy masterfds vao readfds để đợi sự kiện
        n_select = select(max_fd + 1, &readfds,NULL,NULL,&timeout); 
        // Hàm này sẽ block chương trình đến khi có 1 sự kiên ready to read xảy ra
        if (n_select < 0)
        {
                perror("SELECT");
                exit(0);
        }
        else
        if (n_select == 0)
        {
            printf("Time out\n");
        }
        else
        {
            for (i = 0; i <= max_fd;i++) // Duyệt tất cả các socket đến max_fd.
            {
                if (FD_ISSET(i,&readfds)) // Nếu serverSock có sự kiện ready to read nghĩa là nó có kết nối mới.
                {
                 int close_fd = 0; // Kiểm tra xem socket có nên được đóng sau khi xử lý không
                    if (i == serverSocket)
                    {                          
                      int newCon = accept(serverSocket,(struct sockaddr*)&clientAddress,&len); // Chấp nhận kết nối đó
                      printf("New connection \n");

                      FD_SET(newCon,&masterfds); // Thêm vào masterfds set để check sự kiện.
                      if (newCon > max_fd ) max_fd = newCon;
                    }
                    else
                    {   // Nhận dữ liệu hoặc sự kiện đóng kết nối từ client
                        char message[100];
                        printf("Receive data in socket %d\n",i);
                        int nrecv = recv(i,message,100,0);
                        if (nrecv == -1)
                        {
                            printf("In socket %d\n",i);
                            perror("RECEIVE");
                            close_fd = 1;
                        }
                        else
                        if (nrecv != 0)
                            {
                                message[nrecv] =0;
                                printf("Client say : %s\n",message);
                                int nsent = send(i,message,strlen(message),0); // Gửi lại cho client.
                                if (nsent == -1)
                                {
                                    printf("In socket %d\n",i);
                                    perror("SEND");
                                    close_fd = 1;
                                }
                            }
                            else
                            {
                                close_fd = 1;
                            }
                    }
                    if (close_fd == 1) 
                    {
                        FD_CLR(i,&masterfds);
                        close(i);
                    }
                }
            }
        }
    }
    while(1);
    return 0;
}
```


***


##Day #4: Ứng dụng chat Client – Server sử dụng C++

###**4.1. Phân tích chức năng**

- Nhiều client chat với nhau thông qua 1 server

- Cho phép gửi file trong khi chat (Tiến trình gửi file không làm block chương trình chat, khi nào gửi xong file thì báo lên là đã gửi). Người nhận lưu file ở thư mục mặc định.

- Socket yêu cầu sử dụng cơ chế cho phép nhiều kết nối đồng thời. Gợi ý các cơ chế: `select`, `epoll`, `threading`...

- Môi trường: Unix (macOS)

###**4.2. Công cụ - môi trường phát triển**

**4.2.1. Sublime text 3 - Makefile**

Sublime Text là một phần mền soạn thảo code đang được rất nhiều nhà lập trình viên sử dụng bởi các tính năng cũng như hiệu năng mà nó mang lại. Không những nó vừa nhẹ, vừa gọn, vừa nhanh mà nó còn hỗ trợ rất nhiệu như plugins, snippets, code auto complete, highlight beautiful, tùy biến giao diện, phím tắt, và rất nhiều thứ khác nữa.

![](http://image.prntscr.com/image/e4c21357cf2d4b0e82627534776944b4.png)

**Makefile**

Khác với các IDE như Code Block, Eclipse, NetBean... **Sublimetext** cơ bản chỉ là 1 trình soạn thảo, nó không tích hợp sẵn các công cụ biên dịch. Vì vậy với các project phức tạp, cần có một kịch bản biên dịch có thể lập trình được, đó chính là **Makefile**.

*Tiện ích Make*

Trong Linux OS có 1 công cụ là make. Đây là một tiện ích rất hay giúp chúng ta đưa ra kịch bản cho việc biên dịch và thực thi một project.

Sử dụng Terminal và gõ make

```c
Nguyens-iMac:~ tuannd$ make
```

Sau khi gõ lệnh make, công cụ sẽ tìm ở thư mục hiện tại 1 file tên là Makefile (makefile). Và thực thi những lệnh trong file này.

![Code Makefile, đặt cùng thư mục với main()](http://image.prntscr.com/image/eb45a24397174e4f93c9210cc29b14a3.png)

###**4.3. Xây dựng server**

Tài liệu: https://github.com/rbaron/multichat

Cấu trúc code server:

![](http://image.prntscr.com/image/04e42f3bd59242e0ab2047a4e321a96f.png) 

**Nguyên lý cơ bản:** Phần server sử dụng `socket` và `pthread` để xử lý các kết nối đến từ client. Chúng ta dùng một vòng lặp chính để liên tục lắng nghe các kết nối mới. Khi có một kết nối mới từ `client`, một `thread` được tạo ra để nhận tin nhắn từ `client` này vào gửi nó đến các client khác. Để đơn giản, tin nhắn mới sẽ được gửi tất các client đang kết nối đến server bằng hàm `SendToAll()`.

**Vòng lặp chính trong `server.cpp`:**

```c
void Server::AcceptAndDispatch() {
  
  Client *c;
  MyThread *t;

  socklen_t cliSize = sizeof(sockaddr_in);

  while(1) {

    c = new Client();
    t = new MyThread();

    //accept(): Block until a new connection arrives.
    c->sock = accept(serverSock, (struct sockaddr *) &clientAddr, &cliSize);

	  if(c->sock < 0) {
	    cerr << "Error on accept";
	  }
	  else {
	    t->Create((void *) Server::HandleClient, c);
	  }
  }
}
```

Hàm `accept()` sẽ chờ, khi có kết nối mới đến, và được chấp nhận. Lúc này một thread mới sẽ được tạo ra để thực hiện hàm `HandleClient()`.

```c
t->Create((void *) Server::HandleClient, c);
```

**Xử lý kết nối từ client `HandleClient()` và cơ chế lock sử dụng `mutex`:**

Các bước xử lý khi 1 client mới đến:
 
+ Lock mutex 
+ Thêm client vào list client, với id của client 
+ Unlock mutex
+ Nhận tin nhắn từ client. Trong lúc nhận, nếu client ngắt kết nối thì xóa client này khỏi list client. Dùng cơ chế lock như khi thêm vào list.
+ Gửi tin nhắn đó đến tất cả client khác bằng hàm `SendToAll()`

Cụ thể: 

```c
void *Server::HandleClient(void *args) {

  Client *c = (Client *) args;
  char buffer[256-25], message[256];
  int index;
  int n;

  //Add client in Static clients <vector>
  MyThread::LockMutex((const char *) c->name);
  
    //Before adding the new client, calculate its id. (Now we have the lock)
    c->SetId(Server::clients.size());
    sprintf(buffer, "Client n.%d", c->id);
    c->SetName(buffer);
    cout << "Adding client with id: " << c->id << endl;
    Server::clients.push_back(*c);

  MyThread::UnlockMutex((const char *) c->name);

  while(1) {
    memset(buffer, 0, sizeof buffer);
    n = recv(c->sock, buffer, sizeof buffer, 0);

    //Client disconnected?
    if(n == 0) {
      cout << "Client " << c->name << " diconnected" << endl;
      close(c->sock);
      
      //Remove client in Static clients <vector> (Critical section!)
      MyThread::LockMutex((const char *) c->name);

        index = Server::FindClientIndex(c);
        cout << "Erasing user in position " << index << " whose name id is: " 
	  << Server::clients[index].id << endl;
        Server::clients.erase(Server::clients.begin() + index);

      MyThread::UnlockMutex((const char *) c->name);

      break;
    }
    else if(n < 0) {
      cerr << "Error while receiving message from client: " << c->name << endl;
    }
    else {
      //Message received. Send to all clients.
      snprintf(message, sizeof message, "<%s>: %s", c->name, buffer); 
      cout << "Will send to all: " << message << endl;
      Server::SendToAll(message);
    }
  }

  //End thread
  return NULL;
}
```

**Hàm gửi đến tất cả các client trong list đang kết nối đến server:**

Hàm này sẽ lock thread cho đến khi tin nhắn được gửi đến cho tất cả các client.

```c
void Server::SendToAll(char *message) {
  int n;
  //Acquire the lock
  MyThread::LockMutex("'SendToAll()'");
 
    for(size_t i=0; i<clients.size(); i++) {
      n = send(Server::clients[i].sock, message, strlen(message), 0);
      cout << n << " bytes sent." << endl;
    }
   
  //Release the lock  
  MyThread::UnlockMutex("'SendToAll()'");
}
```

**Biên dịch và chạy Server**

Biên dịch sử dụng `Makefile`, chúng ta chạy lệnh `make` (Từ thư mục chưa Makefile):

```c
Nguyens-iMac:Server tuannd$ make
```

Sau khi biên dịch, trong thư mục `bin` sẽ có ứng dụng `chat`, khởi động ứng dụng bằng `./bin/chat`

Kết quả:

```c
Nguyens-iMac:Server tuannd$ ./bin/chat
Starting server at host 127.0.0.1 and port 30696!
Mutex initialized.
Waiting for client...
``` 
Phần tiếp theo chúng ta sẽ tìm hiểu về Client viết trên thư viện QT, kết nối đến Server đang chạy này.

##**Day #5. QT C++ - Lập trình GUI cho ứng dụng chat**

###**5.1. Giới thiệu về QT***

Các đặc điểm của QT:

1. Đa nền tảng Qt có thể chạy trên mọi hệ điều hành như Linux, Windows, Mac
1. Các trình editor thân thiện và dễ sử dụng.
1. Hỗ trợ vim editor ( vim editor là một advance editor và có thể lập trình được các key, và xài hotkey rất nhanh ).
1. Sử dụng miễn phí: chúng ta không phải trả bất cứ một phí nào để download và sử dụng nó.

Giao diện thiết kế GUI của QT creator:

![QT Creator](http://image.prntscr.com/image/6cb5850e9dc74d9fb7461ac255f564c2.png)

###**5.2. Thư viện `QTcpSocket` kết nối đến server***

Nguồn tham khảo: http://doc.qt.io/qt-5/QTcpSocket.html

Để có thể sử dụng được `QTcpSocket` chúng ta cần thêm `qmake` trong cấu hình của project QT:

```c
QT += network
```

![](http://image.prntscr.com/image/693c8b10d6f54e049f105b840c1fc802.png)

Bắt đầu một kết nối sử dụng QTcpSocket:

```c
void SocketTest::Test()
{
    socket = new QTcpSocket(this);
    qDebug() << "Connecting,..";
    socket->connectToHost(host, port);
}
```

Thông số `host` và `port` sẽ được lấy từ text box trên giao diện. Hiện tại server đang chờ kết nối ở cổng `30696`.

###**5.3. Luồng xử lý chính của app chat client GUI***

1. Kết nối đến server bằng cách nhập thôn tin host và port, sau đó bấm kết nối.
1. Đọc các thông tin server trả về, hiển thị giao diện
1. Gửi tin nhắn đến server
1. Phần gửi file: Chọn file trên giao diện, gửi file. Nhận file, lưu vào thư mục.

2 class chính của ứng dụng: 

**Class xử lý kết nối sockettest.cpp:** Kết nối, nhận và gửi tin lên server

```c
// SocketTest.cpp

#include "sockettest.h"
#include "mainwindow.h"
#include <QTextCodec>

SocketTest::SocketTest(QObject *parent) :
    QObject(parent)
{
}

void SocketTest::setHostPort(QString iHost, int iPort ){
    host = iHost;
    port = iPort;
}

void SocketTest::Test()
{
    socket = new QTcpSocket(this);
    connect(socket, SIGNAL(connected()), this, SLOT(connected()));
    connect(socket, SIGNAL(readyRead()), this, SLOT(readyRead()));
    connect(socket, SIGNAL(bytesWritten(qint64)), this, SLOT(bytesWritten(qint64)));

    qDebug() << "Connecting,..";
    socket->connectToHost(host, port);

}

void SocketTest::sendMessage(const char *data){
     socket->write(data);
}

void SocketTest::connected()
{
    qDebug() << "Connected!";
    readyUpdateStatus(1);
    socket->write("You already joined this chat box!!");
}

void SocketTest::disconnected()
{
    qDebug() << "Disconnected!";
}

void SocketTest::bytesWritten(qint64 bytes)
{
    qDebug() << "We wrote: " << bytes;
}

void SocketTest::readyRead()
{
    qDebug() << "Reading...";
    QString message = socket->readAll();
    qDebug() << message;
    readyUpdateUI(message);
}

void SocketTest::readyUpdateUI(QString mess)
{
    emit signalUpdateUI(mess);
}
// Update stutus connection
void SocketTest::readyUpdateStatus(int st)
{
    emit signalUpdateStatus(st);
}

```

**Class xử lý hiển thị trên giao diện:** Nhận tín hiệu từ class `sockettest.cpp` hiển thị trên giao diện. Nhận thông tin người dùng nhập vào và gửi đi.

```c

#include "mainwindow.h"
#include "ui_mainwindow.h"
#include "sockettest.h"
#include <QtDebug>
#include <QDir>
#include <QFileDialog>

QStringListModel *model;
QStringList listMessage;
SocketTest mTest;
int connectionStatus = 0;

MainWindow::MainWindow(QWidget *parent) :
    QMainWindow(parent),
    ui(new Ui::MainWindow)
{
    ui->setupUi(this);
    model = new QStringListModel(this);
    listMessage << "Welcome to my chat app!";
    listMessage.append("All messages will be shown here...\n");
    model->setStringList(listMessage);
    ui->listMessage->setModel(model);
    ui->listMessage->setEditTriggers(QAbstractItemView::NoEditTriggers);
    // connect to Socket, get message...
    connect(&mTest, SIGNAL(signalUpdateUI(QString)), this, SLOT(updateListMessage(QString)));

    // connect to Socket, get connection status
    connect(&mTest, SIGNAL(signalUpdateStatus(int)), this, SLOT(updateConnectionStatus(int)));
}

MainWindow::~MainWindow()
{
    delete ui;
}

//Handle when click connectButton
void MainWindow::on_connectButton_clicked()
{
    QString s = ui->textHost->toPlainText() + " - " + ui->textPort->toPlainText();
    qDebug() << s;
    mTest.setHostPort(ui->textHost->toPlainText(),ui->textPort->toPlainText().toInt());
    mTest.Test();
}

// Handle when click sendButton
void MainWindow::on_sendButton_clicked()
{
    // Check connection status
    if (connectionStatus == 1) {
        QString mes = ui->yourMessage->toPlainText();
        mTest.sendMessage(mes.toUtf8());
        ui->yourMessage->clear();
    } else if (connectionStatus == 0){
        updateListMessage("Please Click on Connect button...");
    } else {
        updateListMessage("Something when wrong :( ");
    }
}

// Handle addFileButton
void MainWindow::on_addFileButton_clicked()
{
    QString pathFile =  openFile();
    if (pathFile != NULL)
    {
        ui->yourMessage->setText(pathFile);
    } else {
        updateListMessage("Can't get your file!");
    }

}


// Update list message on UI
void MainWindow::updateListMessage(QString message)
{
    listMessage.append(message);
    model->setStringList(listMessage);
    ui->listMessage->setModel(model);
}

// Update Connection status on button
void MainWindow::updateConnectionStatus(int status)
{
    QPalette pal = ui->connectButton->palette();
    ui->connectButton->setAutoFillBackground(true);
    // Disconnected
    if (status == 0) {
        connectionStatus = 0;
        pal.setColor(QPalette::Button, Qt::gray);
        ui->connectButton->setPalette(pal);
        ui->connectButton->setText("Disconnected!");
    }
    // Connected
    if (status == 1) {
        connectionStatus = 1;
        pal.setColor(QPalette::Button, Qt::green);
        ui->connectButton->setPalette(pal);
        ui->connectButton->setText("Connected!");
        ui->connectButton->setDisabled(true);
    }
    // Error
    if (status == 2) {
        connectionStatus = 2;
        pal.setColor(QPalette::Button, Qt::yellow);
        ui->connectButton->setPalette(pal);
        ui->connectButton->setText("Error!");
    }
}

// Choice file, get path file

QString MainWindow::openFile()
{
    QString filename =  QFileDialog::getOpenFileName(
          this,
          "Open Document",
          QDir::currentPath(),
          "All files (*.*) ;; Document files (*.doc *.rtf);; PNG files (*.png)");

    if( !filename.isNull() )
    {
      qDebug() << "selected file path : " << filename.toUtf8();
      return filename;
    }
    return NULL;
}


``` 

##**Day #6: Tìm hiểu thêm Cơ chế hoạt động của Signal và Slot**

Nguồn: http://phocode.com/qt-5-c/qt-5-c-co-che-hoat-dong-cua-signal-va-slot/

Trong lập trình GUI thì có một thứ rất quan trọng đó là sự kiện (event), khi một sự kiện nào đó xảy ra thì sẽ có các đối tượng xử lý sự kiện đó. Chẳng hạn như khi click vào nút X trên góc cửa sổ thì thoát chương trình. Qt xử lý sự kiện bằng cách tạo ra Signal và Slot. Trong một số bài trước chúng ta đã tìm hiểu sơ qua về cơ chế này, trong bài này chúng ta sẽ tìm hiểu kỹ hơn.

###**6.1. Signal**

Signal tiếng Việt có nghĩa là tín hiệu. Trong Qt, khi một sự kiện nào đó xảy ra, một signal sẽ được phát đi giống như đài truyền hình phát sóng vậy, thực ra nó chỉ là một phương thức của một lớp nhưng không có phần thân hàm {}. Các lớp Widget có sẵn trong Qt có rất nhiều signal được định nghĩa sẵn, và chúng ta cũng có thể viết các signal riêng cho các lớp của chúng ta. Signal không có kiểu trả về, kiểu trả về của signal luôn luôn là void.

###**6.2. Slot**

Slot chẳng qua cũng là một phương thức bình thường của một lớp, các phương thức này sẽ được gọi khi có một signal nào đó được phát đi. Cũng giống như signal, các lớp Widget trong Qt cũng có sẵn rất nhiều slot và chúng ta cũng có thể viết slot cho lớp của riêng chúng ta.

###**6.3.Connect**

Signal và slot được kết nối qua từng đối tượng (chứ không phải qua từng lớp như nhiều bạn vẫn nghĩ). Tức là chúng ta chỉ có kết nối đối tượng này với đối tượng kia chứ không kết nối lớp này với lớp kia, giả sử chúng ta có đối tượng object1, object2 thuộc lớp A và object3 thuộc lớp B thì chúng ta chỉ có thể kết nối object1->object2, object1->object3 hoặc object3->object2 chứ không kết nối lớp A đến lớp B.

Khi kết nối như vậy thì một đối tượng sẽ làm vai trò phát signal, một đối tượng sẽ nhận signal. Đối tượng phát signal có thể phát các signal và cứ mỗi lần phát như vậy thì đối tượng nhận signal tương ứng sẽ thực thi slot của đối tượng đó.

Một signal có thể kết nối đến nhiều slot và một slot có thể kết nối đến nhiều signal.

Slot sẽ được gọi khi có signal tương ứng được phát ra, nhưng vì slot cũng là một phương thức bình thường như bao phương thức khác nên chúng ta cũng có thể gọi chúng như gọi phương thức bình thường vậy.

Tham số của signal phải ít hơn hoặc bằng tham số của slot. Khi một signal được phát đi, nó sẽ mang theo dữ liệu là các tham số của nó, và slot nhận signal này sẽ nhận các tham số đó thông qua tham số của nó. Thứ tự các tham số của signal và slot phải giống nhau, chẳng hạn như signal gửi 1 int, sau đó là 1 string thì slot cũng phải nhận 1 int rồi mới tới string.

Một signal cũng có thể kết nối đến một signal khác, tức là như thế sẽ phát ra 2 signal.

![Minh họa signal và slot](https://i0.wp.com/doc.qt.io/qt-4.8/images/abstract-connections.png)

Trong Project chat client, chúng ta sử dụng signal và slot khi update danh sách tin nhắn realtime.

Bất kì khi nào có tin nhắn mới, sẽ có signal `signalUpdateUI()` để yêu cầu update lại list message: hàm `updateListMessage()` trong `mainwindow.cpp`.

##**Day #7: Tổng kết**

Sau khi tìm hiểu và xây dựng ứng dụng chat, các kiến thức học được: 

- C++: 4 tính chất cơ bản của hướng đối tượng: Trừu tượng, Kế thừa, Bao đóng, Đa hình. `Makefile` trên Linux

- Socket: Cơ chế hoạt động, kết nối

- Multithreading: cơ chế lock mutex

- QT: Slot, Signal, connect để xử lý các event trên GUI.
