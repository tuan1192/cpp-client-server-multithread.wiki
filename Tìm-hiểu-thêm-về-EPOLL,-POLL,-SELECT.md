Nguồn tiếnh Anh: http://amsekharkernel.blogspot.com/2013/05/what-is-epoll-epoll-vs-select-call-and.html 

## EPOLL là gì? Epoll vs Poll vs Select?
-----------

Ngày này  trong thế giới internet, như số lượng người dùng đang gia tăng từng ngày và để hỗ trợ lượng người sử dụng khổng lồ này, cần có các máy chủ HTTP hiệu quả hơn.

Một vấn đề thường gặp trong máy chủ HTTP có khả năng mở rộng là làm thế nào để đảm bảo rằng các máy chủ xử lý một số lượng lớn các kết nối cùng lúc mà không làm giảm hiệu suất.

Cách tiếp cận hướng sự kiện (`event-driven approach`) thường được thực hiện trong các máy chủ mạng hiệu năng cao để xử lý một số lượng lớn các kết nối đồng thời (`concurrent connections`) trên một vài máy chủ.

Trong máy chủ hướng sự kiện quan trọng là các máy chủ tập trung vào các kết nối có thể được phục vụ mà không ngăn chặn quá trình chính của nó.


##**EPOLL là gì?**
-----------

epoll - I/O event notification facility

Các cơ chế sự kiện Epoll được thiết kế để mở rộng quy mô với số lượng lớn kết nối. (Lớn hơn Select và poll)

##**Select Vs poll Vs Epoll**
-----------

Một trong những vấn đề với `select` và `poll` là trong một lời gọi chúng phải thông báo cho kernel của tất cả các sự kiện liên quan, bao gồm các sự kiện mới. 

Điều này có thể dẫn đến các chi phí lớn, đặc biệt là trong môi trường với số lượng lớn các kết nối và tương đối ít các sự kiện mới xảy ra.

Nếu máy chủ ứng dụng của bạn là mạng chuyên sâu (ví dụ, 1000s kết nối đồng thời hoặc cần một kết nối tốc độ cao), bạn sẽ cần thực sự nghiêm túc đánh giá về hiệu suất.
 
Tình trạng này thường được gọi là vấn đề `c10k`. Với `select()` hoặc thăm `poll()`, máy chủ mạng của bạn sẽ hầu như không thực hiện bất kỳ điều hữu ích, nhưng lại lãng phí chu kỳ CPU với tải cao.

##**Vấn đề c10k**
-----------

Suppose that there are 10,000 concurrent connections. Typically, only a small number of file descriptors among them, say 10, are ready to read.
The rest 9,990 file descriptors are copied and scanned for no reason, for every select()/poll() call.

Another Example as :

The cost of  Epoll is closer to the number of file descriptors that actually have events on them.
If you're monitoring 200 file descriptors, but only 100 of them have events on them, then you're (very roughly) only paying for those 100 active file descriptors.
This is where Epoll tends to offer one of its major advantages over select. If you have a thousand clients that are mostly idle,
then when you use select you're still paying for all one thousands of them. However, with Epoll, it's like you've only got a few - you're only paying for the ones that are active at any given time.

All this means that epoll will lead to less CPU usage for most workloads

Time Complexity
=============

Select  -> O(n)   Epoll -> O(1)

Select calls, which are O(n), epoll is an O(1) algorithm – this means that it scales well as the number of watched file descriptors increase.
select uses a linear search through the list of watched file descriptors, which causes its O(n) behaviour, whereas epoll uses callbacks in the kernel file structure.

Another fundamental difference of epoll is that it can be used in an edge-triggered, as opposed to level-triggered, fashion.
 This means that you receive “hints” when the kernel believes the file descriptor has become ready for I/O, as opposed to being told “I/O can be carried out on this file descriptor”.

No of clients support is a Limitation in Select Call
==============================================
Using Select() call, Max number of clients it handle is 1024 (1k).

In other words, server is able to handle only 1024 client after which connections are failing.
Increased per process max open files (1024) to 100000 and still the connections failed at 1024.

select limitation

select fails after 1024 fds as FD_SETSIZE max to 1024.
As a natural progression poll was tried next to overcome max open fd issue.

poll limitation
poll solves the max fd issue. But as the number of concurrent clients started increasing, performance dropped drastically.
Poll implementation does O(n) operations internally and performance drops as number of fds increases.

epoll
Epoll solved both problems and gave awesome performance.

Triggering modes
=============

Edge Triggered Mode
 Level Triggered Mode

Epoll provides both edge-triggered and level-triggered modes. 

In edge-triggered mode, a call to epoll_wait will return only when a new event is en queued with the epoll object, while in level-triggered mode, epoll_wait will return as long as the condition holds.

For instance, if a pipe, registered with epoll, has received data, a call to epoll_wait will return, signaling the presence of data to be read.
Suppose the reader only consumed part of data from the buffer. In level-triggered mode, further calls to epoll_wait will return immediately, as long as the pipe's buffer contains data to be read.
In edge-triggered mode, however, epoll_wait will return only once new data is written to the pipe

To Understand Better…..

When an FD becomes read or write ready, you might not want necessarily want to read (or write) all the data immediately.

Level-triggered epoll will keep nagging you as long as the FD remains ready, whereas edge-triggered won't bother you again until the next time you get an EAGAIN
(so it's more complicated to code around, but can be more efficient depending on what you need to do).

Say you're writing from a resource to an FD. If you register your interest for that FD becoming write ready as level-triggered, you'll get constant notification that the FD is still ready for writing.
If the resource isn't yet available, that's a waste of a wake-up, because you can't write any more anyway.

If you were to add it as edge-triggered instead, you'd get notification that the FD was write ready once, then when the other resource becomes ready you write as much as you can.
Then if write(2) returns EAGAIN, you stop writing and wait for the next notification.

The same applies for reading, because you might not want to pull all the data into user-space before you're ready to do whatever you want to do with it
 (thus having to buffer it, etc etc). With edge-triggered epoll you get told when it's ready to read, and then can remember that and do the actual reading "as and when".