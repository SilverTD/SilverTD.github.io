---

title: Lập luận để suy ra dạng Lagrangian của một hạt tự do (1/12/2026)
description: Lập luận để suy ra dạng Lagrangian của một hạt tự do.
---
## Mở đầu
Hôm nay là ngày sinh nhật của mình :D (1/12/2026) và mình đã chính thức 19 tuổi, do đó mình muốn đăng một bài gì đó để lưu lại kỉ niệm này. Mình có lướt qua một số note cũ thì có các note cũ về vấn đề suy ra dạng hàm Lagrangian của một hạt tự do trong quá trình mình đọc cuốn <i>Mechanics (Course of theoretical physics, V. 1) của Landau - Lifshitz</i>.

Đây là một bản ghi chép của mình trong quá trình mình tự học cơ học lý thuyết vào năm lớp 12, có một điều mình phải công nhận là cuốn này đọc rất khó hiểu, Landau viết sách rất ngắn gọn và cô đọng. Nếu phải minh họa thì một vấn đề sách khác sẽ phải viết ít nhất 5 trang, trong khi Landau sẽ viết nó chỉ trong 5 dòng @@, cơ mà nếu cố gắng thì sẽ giải nén được hết thôi và khi đã hiểu rồi thì đó sẽ là một thành tựu rất lớn ^^.

## Nguyên lý tương đối Galileo
Để xem xét các hiện tượng cơ học cần phải chọn hệ quy chiếu. Các định luật chuyển động nói chung có dạng khác nhau đối với các hệ quy chiếu khác nhau. Khi một hệ quy chiếu tùy ý được chọn, có thể xảy ra trường hợp các quy luật điều chỉnh ngay cả những hiện tượng rất đơn giản cũng trở nên rất phức tạp. Vấn đề nảy sinh một cách tự nhiên là tìm ra một hệ quy chiếu trong đó các định luật cơ học có dạng đơn giản nhất.

Nếu chúng ta chọn một hệ quy chiếu bất kỳ, không gian sẽ trở nên không đồng nhất (inhomogeneous) và không đẳng hướng (anisotropic). Điều này có nghĩa là, ngay cả khi một vật không chịu tác động từ bất kỳ vật nào khác, các vị trí khác nhau của nó trong không gian hoặc các hướng khác nhau của nó sẽ không còn tương đương về mặt cơ học.

Điều tương tự cũng xảy ra đối với thời gian: thời gian sẽ không đồng nhất (inhomogeneous), nghĩa là các thời điểm khác nhau sẽ không còn có tính chất tương đương. Những tính chất như vậy của không gian và thời gian sẽ khiến việc mô tả các hiện tượng cơ học trở nên phức tạp.

<b>Ví dụ</b>: Một vật tự do (không chịu bất kỳ tác động ngoại lực nào) sẽ không thể duy trì trạng thái nghỉ. Tại một thời điểm vận tốc của nó bằng 0, thì ngay lập tức, nó sẽ bắt đầu chuyển động theo một hướng nào đó.

Tuy nhiên, người ta thấy rằng luôn có thể chọn hệ quy chiếu trong đó không gian đồng nhất và đẳng hướng và thời gian đồng nhất. Đây được gọi là <b>hệ quy chiếu quán tính</b>. Đặc biệt, trong một hệ quy chiếu như vậy một vật tự do đang đứng yên tại một thời điểm nào đó thì luôn luôn đứng yên.

Bây giờ chúng ta có thể rút ra một số suy luận ngay lập tức liên quan đến dạng hàm Lagrange của một hạt, chuyển động tự do, trong một hệ quy chiếu quán tính.

**Tính đồng nhất của không gian và thời gian** (Homogeneity of space and time):
- Không gian và thời gian trong hệ quy chiếu quán tính là **đồng nhất**:
    - Không gian đồng nhất: Không có vị trí nào trong không gian được "ưu tiên" hơn vị trí khác. Các định luật cơ học không phụ thuộc vào vị trí $\vec{r}$ của vật.
    - Thời gian đồng nhất: Không có thời điểm nào trong thời gian được "ưu tiên" hơn thời điểm khác. Các định luật cơ học không phụ thuộc vào thời gian $t$.
- **Hệ quả**: Lagrangian $\mathcal{L}$ không thể phụ thuộc trực tiếp vào vector vị trí $\vec{r}$ hoặc thời gian $t$ mà chỉ có thể là hàm của vận tốc $\vec{v}$. (Hiểu đơn giản là thay đổi vị trí của hạt thì Lagrangian là không đổi).

**Tính đẳng hướng của không gian** (Isotropy of space):
- Không gian trong hệ quy chiếu quán tính là **đẳng hướng**, nghĩa là không có hướng nào trong không gian được "ưu tiên" hơn hướng khác.
- **Hệ quả**: Lagrangian $\mathcal{L}$ không thể phụ thuộc vào hướng của vận tốc $\vec{v}$. Nó chỉ có thể phụ thuộc vào **độ lớn** (hay bình phương độ lớn) của vận tốc, tức là $\lvert \vec{v} \rvert^2 = v^2$.

Kết hợp 2 điều trên ta suy ra được dạng hàm của Lagrangian chỉ phụ thuộc vào bình phương vận tốc:

$$
\mathcal{L} = \mathcal{L}(v^2)
$$

Vì Lagrangian là độc lập với vector vị trí $\vec{r}$ nên ta có $\partial \mathcal{L}/\partial \vec{r} = 0$, và phương trình Lagrange:

$$
\frac{d}{dt}\frac{\partial \mathcal{L}}{\partial \vec{v}} = 0 \implies \vec{v} = \overrightarrow{const}
$$

Ta kết luận rằng, trong một hệ quy chiếu quán tính, các chuyển động tự do đều diễn ra với vận tốc không đều về cả độ lớn và hướng. Đây là <b>định luật về quán tính</b>.

Nếu chúng ta xem xét, ngoài hệ quy chiếu quán tính, một hệ quy chiếu khác chuyển động thẳng đều so với hệ quy chiếu quán tính ban đầu, thì các định luật của chuyển động tự do trong hệ quy chiếu mới sẽ giống hệt với trong hệ quy chiếu ban đầu: chuyển động tự do vẫn diễn ra với vận tốc không đổi.

Thí nghiệm cho thấy rằng không chỉ các định luật chuyển động tự do giống nhau trong hai hệ quy chiếu, mà các hệ quy chiếu này hoàn toàn tương đương về mọi mặt cơ học. Do đó, không chỉ có một mà có vô số hệ quy chiếu quán tính chuyển động tương đối với nhau theo đường thẳng và với vận tốc không đổi. Trong tất cả các hệ quy chiếu này, các tính chất của không gian và thời gian đều giống nhau, và các định luật cơ học cũng giống nhau. Đây chính là nguyên lý tương đối của Galileo, một trong những nguyên lý quan trọng nhất của cơ học.

Cuộc thảo luận ở trên chỉ ra khá rõ ràng rằng hệ quy chiếu quán tính có những tính chất đặc biệt, do đó, theo quy luật, chúng nên được sử dụng trong nghiên cứu các hiện tượng cơ học. Trong phần tiếp theo, trừ khi có quy định cụ thể ngược lại, chúng ta sẽ chỉ xét các hệ quy chiếu quán tính.

Sự tương đương cơ học hoàn toàn giữa vô số các hệ quy chiếu như vậy cũng cho thấy rằng không có một "hệ quy chiếu tuyệt đối" nào được ưu tiên hơn các hệ quy chiếu khác.

Tọa độ $\vec{r}$ và $\vec{r}'$ của một điểm cho trước trong hai hệ quy chiếu K và K' khác nhau, trong đó hệ quy chiếu sau chuyển động so với hệ quy chiếu trước với vận tốc $\vec{V}$, liên hệ với nhau bởi:

$$
\vec{r} = \vec{r}' + \vec{V}t
$$

Ở đây, ta đã ngầm hiểu rằng thời gian là giống nhau trong cả 2 hệ quy chiếu

$$
t = t'
$$

(Giả định rằng thời gian là tuyệt đối là một trong những nền tảng của cơ học cổ điển).
Hai công thức trên được gọi là biến đổi Galileo. Nguyên lý tương đối của Galileo có thể được phát biểu rằng: các phương trình cơ học mô tả chuyển động không thay đổi (bất biến) khi ta thực hiện bất kỳ phép biến đổi nào thuộc loại này.
## Lagrangian cho một hạt tự do
Bây giờ chúng ta sẽ đi tìm dạng Lagrangian, và đầu tiên ta sẽ xét trường hợp đơn giản nhất, đó là chuyển động tự do của một hạt trong hệ quy chiếu quán tính. Như ta đã thấy, Lagrangian trong trường hợp này chỉ phụ thuộc vào bình phương vận tốc. Để tìm dạng hàm này, ta cần sử dụng nguyên lý tương đối Galileo. Nếu một hệ quy chiếu quán tính $K$ di chuyển với một vận tốc vô cùng bé $\vec{\epsilon}$ đối với một hệ quy chiếu quán tính $K'$ khác, từ đó ta có vận tốc $\vec{v}' = \vec{v} + \vec{\epsilon}$. Vì các phương trình mô tả chuyển động phải có cùng dạng trong mỗi hệ quy chiếu quán tính, Lagrangian $\mathcal{L}(v^2)$ phải được chuyển đổi thành một hàm $\mathcal{L}'$ khác hàm $\mathcal{L}(v^2)$, nếu có, chỉ bởi một đạo hàm toàn phần theo thời gian của một hàm phụ thuộc tọa độ và thời gian.

Ta có $\mathcal{L}' = \mathcal{L}(v'^2) = \mathcal{L}(v^2 + 2\vec{v} \cdot \vec{\epsilon} + \epsilon^2)$. Khai triển Taylor theo $\vec{\epsilon}$ và bỏ qua các bậc lớn hơn bậc 1, ta có được:

$$
\mathcal{L}(v'^2) = \mathcal{L}(v^2) + \frac{\partial L}{\partial v^2} 2\vec{v} \cdot \vec{\epsilon}
$$

Số hạng thứ hai là một đạo hàm toàn phần theo thời gian nếu nó là một hàm phụ thuộc tuyến tính vào vận tốc $\vec{v}$. Từ đây $\partial \mathcal{L}/ \partial v^2$ là không phụ thuộc vào vận tốc, Lagrangian trong trường hợp này tỉ lệ thuận với bình phương vận tốc:

$$
\mathcal{L} = \frac{1}{2}mv^2
$$

Thực tế là Lagrangian thuộc dạng này thỏa mãn nguyên lý tương đối Galileo đối với một vận tốc vô cùng bé, điều này cũng đúng đối với một vận tốc tương đối $\vec{V}$ hữu hạn của hệ quy chiếu $K'$ đối với $K$.

> Hiểu đơn giản là Lagrangian có dạng như trên khi khai triển Taylor cho các bậc cao hơn (tức có thêm đạo hàm cấp 2, 3, 4,...) thì các đạo hàm này đều bằng 0, dẫn đến các số hạng bậc cao hơn sẽ tự động bị triệt tiêu chỉ còn số hạng bậc nhất.

$$
\mathcal{L}' = \frac{1}{2}mv'^2 = \frac{1}{2}m(\vec{v} + \vec{V})^2 = \frac{1}{2}m(v^2 + 2\vec{v} \cdot \vec{V} + V^2)
$$

hoặc ta có thể viết dưới dạng:

$$
\mathcal{L}' = \mathcal{L} + \frac{d}{dt}\left( m\vec{r}\cdot\vec{V} + \frac{1}{2}mV^2t \right)
$$

Số hạng thứ 2 là đạo hàm toàn phần của một hàm $f(\vec{r}, t)$ do đó không ảnh hưởng đến dạng phương trình chuyển động của hệ.

### Ghi chú:

> Of course, the relative velocity $\vec{\epsilon}$ does _not_ need to be very small. However, for _finding_ the form of the Lagrangian $L(v^2)$, it is _sufficient_ to consider only an infinitesimal Galilei boost, facilitating the task considerably. However, once you have found $L(v^2) \propto v^2$, it is easy to convince yourself that $\vec{v}$ and $\vec{v} + \vec{V}$ (for arbitrarily large $\vec{V}$) differ only by a total time derivative (being thus physically equivalent).

**Có thể phần tìm dạng Lagrangian là phần khó hiểu nhất, tại sao ta cần vận tốc tương đối $\vec{\epsilon}$ là vô cùng bé ?**

Cá nhân mình nghĩ là ban đầu ta làm việc với vận tốc tương đối $\vec{\epsilon}$ vô cùng bé nhằm dễ dàng hơn, khi khai triển Taylor các số hạng bậc cao hơn của $\epsilon$ sẽ được bỏ qua chỉ còn số hạng bậc nhất. Từ đó ta dễ dàng nhận thấy để phương trình chuyển động là không đổi khi thay đổi hệ quy chiếu quán tính thì Lagrangian $\mathcal{L}'$ khác với $\mathcal{L}$ bởi một đạo hàm toàn phần theo thời gian của một hàm **chỉ phụ thuộc vào thời gian $t$ và tọa độ suy rộng $q$ nào đó**.

Dẫn đến ta tìm được $\partial \mathcal{L}/ \partial v^2 = const$, tức Lagrangian chỉ phụ thuộc vào $v^2$ và nó thỏa mãn nguyên lý tương đối Galileo cho vận tốc $\epsilon \ll 1$, bây giờ nếu khai triển các bậc cao hơn của $\epsilon$ thì các số hạng này tự động biến mất (ta đã giải thích ở trên). Do đó Lagrangian dạng này cũng đúng đối với các vận tốc hữu hạn $\vec{V}$.

Tóm lại, ta làm việc với vận tốc $\epsilon \ll 1$ đầu tiên nhằm dễ dàng tìm được dạng Lagrangian phù hợp cho lúc này, từ đó ta nhận thấy nó cũng đúng đối với một vận tốc hữu hạn $\vec{V}$

## Áp dụng Lagrangian cho từng hệ tọa độ
Có một trick lỏ theo như trong sách của Landau là:

$$
v^2 = \left( \frac{dl}{dt} \right)^2 = \frac{dl^2}{dt^2}
$$

Tuy nhiên, mình vẫn không thích cách dùng trick lỏ này lắm.
### 1. Hệ tọa độ Descartes
Trong hệ tọa độ Descartes ta có vi phân quãng đường: $dl^2 = dx^2 + dy^2 + dz^2$:

$$
\mathcal{L} = \frac{1}{2}m(\dot{x}^2 + \dot{y}^2 + \dot{z}^2)
$$

### 2. Hệ tọa độ trụ
Trong hệ tọa độ trụ ta có vi phân quãng đường: $dl^2 = dr^2 + r^2d\phi^2 + dz^2$:

$$
\mathcal{L} = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\phi}^2 + \dot{z}^2)
$$

### 3. Hệ tọa độ cầu
Trong hệ tọa độ trụ ta có vi phân quãng đường: $dl^2 = dr^2 + r^2d\theta^2 + r^2 sin^2\theta d\phi^2$:

$$
\mathcal{L} = \frac{1}{2}m(\dot{r}^2 + r^2\dot{\theta}^2 + r^2\dot{\phi}sin^2\theta)
$$
