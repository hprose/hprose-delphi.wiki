# 简介

尽管 Delphi 的 VCL/CLX 和 Free Pascal 的 FCL 本身提供了一些 List 类型（例如：TList，TInterfaceList，TStringList 等），但这些 List 类型在处理混合类型数据时并不方便。

比如 TList 中的元素都是无类型指针，虽然指针可以指向任何类型，但是却无法在同一个 TList 对象中同时存放指向几种不同类型数据的指针，因为这样原本的数据类型在 TList 对象中丢失了，当取出元素指针时您无法获知这个指针指向的究竟是何种类型的数据。

而 TInterfaceList 的元素都是接口，无法存放接口以外的类型。

TStringList 既可以作为一个纯粹存放字符串元素的 List，也可以作为一个通过字符串来存取对象的 Map，不过它不是通过 Hash 方式查找的，所以效率不高，操作方式也不同于一般的 Map 类型，不是很方便。而且，用它也无法存取字符串和对象以外的类型。

Delphi 2009 以后引入的泛型容器基本上解决了上述问题，但是对于低版本的 Delphi 和 FreePascal 来说，却无法使用。

为了解决这个问题，Hprose 提供了一套可变类型的 List。

