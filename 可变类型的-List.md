# 简介

尽管 Delphi 的 VCL/CLX 和 Free Pascal 的 FCL 本身提供了一些 List 类型（例如：TList，TInterfaceList，TStringList 等），但这些 List 类型在处理混合类型数据时并不方便。

比如 TList 中的元素都是无类型指针，虽然指针可以指向任何类型，但是却无法在同一个 TList 对象中同时存放指向几种不同类型数据的指针，因为这样原本的数据类型在 TList 对象中丢失了，当取出元素指针时您无法获知这个指针指向的究竟是何种类型的数据。

而 TInterfaceList 的元素都是接口，无法存放接口以外的类型。

TStringList 既可以作为一个纯粹存放字符串元素的 List，也可以作为一个通过字符串来存取对象的 Map，不过它不是通过 Hash 方式查找的，所以效率不高，操作方式也不同于一般的 Map 类型，不是很方便。而且，用它也无法存取字符串和对象以外的类型。

Delphi 2009 以后引入的泛型容器基本上解决了上述问题，但是对于低版本的 Delphi 和 FreePascal 来说，却无法使用。

为了解决这个问题，Hprose 提供了一套可变类型的 List。

这套可变类型的 List 是基于接口来实现的，因此具有引用计数的自动内存管理功能。

# 继承关系图

```
                      +--------------+                                                  
                      |IReadWriteSync|                                                  
                      +--------------+                                                  
                              |                                                         
                              v                                                         
+-----------------+   +--------------+           +---------------+                      
|TInterfacedObject|   |IImmutableList|           |IListEnumerator|                      
+-----------------+   +--------------+           +---------------+                      
         |                    |                                                         
         v                    v                                                         
  +-------------+          +-----+                                                      
  |TAbstractList|<---------|IList|                                                      
  +-------------+          +-----+                                                      
         |                    |                                                         
         v                    v                                                         
   +----------+         +----------+                   +-----------+    +-----------+   
+--|TArrayList|<--------|IArrayList|------------------>|IHashedList|--->|THashedList|--+
|  +----------+         +----------+                   +-----------+    +-----------+  |
|        |                    |                              |                ^        |
|        |                    |                              |                |        |
|        +--------------------+------------------------------+----------------+        |
|                             |                              |                         |
|                             v                              v                         |
|                +-------------------------+   +--------------------------+            |
|                |ICaseInsensitiveArrayList|   |ICaseInsensitiveHashedList|            |
|                +-------------------------+   +--------------------------+            |
|                             |                              |                         |
|                             v                              v                         |
|                +-------------------------+   +--------------------------+            |
+--------------->|TCaseInsensitiveArrayList|   |TCaseInsensitiveHashedList|<-----------+
                 +-------------------------+   +--------------------------+             
```

# IImmutableList 接口

`IImmutableList` 接口中提供了一些对列表只读操作的一些方法和属性，其定义如下：

```delphi
IImmutableList = interface(IReadWriteSync)
  ['{1D116D24-E964-E019-FC27-AFE4BF2A181D}']
    function Get(Index: Integer): Variant;
    function GetCapacity: Integer;
    function GetCount: Integer;
    function Contains(const Value: Variant): Boolean;
    function GetEnumerator: IListEnumerator;
    function IndexOf(const Value: Variant): Integer;
    function LastIndexOf(const Value: Variant): Integer;
    function Join(const Glue: string = ',';
                  const LeftPad: string = '';
                  const RightPad: string = ''): string;
    procedure Lock;
    procedure Unlock;
    function ToArray: TVariants; overload;
    function ToArray(VarType: TVarType): Variant; overload;
    function First: Variant;
    function Last: Variant;
    property Item[Index: Integer]: Variant read Get; default;
    property Capacity: Integer read GetCapacity;
    property Count: Integer read GetCount;
  end;
```

它是 `IList` 的父接口。

你可能会奇怪 `IImmutableList` 作为一个不变列表接口，其实是不需要锁的，为何要继承 `IReadWriteSync` 接口呢？

原因是 Delphi 的接口本身只支持单继承。如果不在 `IImmutableList` 中继承 `IReadWriteSync` 接口的话，就没有办法在 `IList` 接口中同时继承 `IImmutableList` 和 `IReadWriteSync` 这两个独立的接口。

`IImmutableList` 中还提供了枚举器操作：

```delphi
    function GetEnumerator: IListEnumerator;
```

该操作返回一个 `IListEnumerator` 接口对象。`IListEnumerator` 接口定义如下：

```delphi
  IListEnumerator = interface
  ['{767477EC-A143-4DC6-9962-A6837A7AEC01}']
    function GetCurrent: Variant;
    function MoveNext: Boolean;
    procedure Reset;
    property Current: Variant read GetCurrent;
  end;
```

有了该操作之后，在 Delphi 2005 以上或 FreePascal 2.5.1 以上的版本中，就可以通过 `for...in` 语句来操作 Hprose 中所有列表接口的对象了。

# IList 接口

该接口继承自 `IImmutableList` 接口。

它在 `IImmutableList` 接口的基础上，增加了添加、删除、修改、排序、翻转等操作。它的定义如下：

```delphi
  IList = interface(IImmutableList)
  ['{DE925411-42B8-4DB3-A00C-B585C087EC4C}']
    procedure Put(Index: Integer; const Value: Variant);
    procedure SetCapacity(NewCapacity: Integer);
    procedure SetCount(NewCount: Integer);
    function Add(const Value: Variant): Integer;
    procedure AddAll(const AList: IImmutableList); overload;
    procedure AddAll(const Container: Variant); overload;
    procedure AddAll(const ConstArray: array of const); overload;
    procedure Assign(const Source: IImmutableList);
    procedure Clear;
    function Compare(const Value1, Value2: Variant): Integer;
    function Delete(Index: Integer): Variant;
    procedure DeleteRange(Index, ACount: Integer);
    procedure Exchange(Index1, Index2: Integer);
    procedure Insert(Index: Integer; const Value: Variant);
    procedure InsertRange(Index: Integer; const AList: IImmutableList); overload;
    procedure InsertRange(Index: Integer; const Container: Variant); overload;
    procedure InsertRange(Index: Integer; const ConstArray: array of const); overload;
    procedure InitLock;
    procedure InitReadWriteLock;
    procedure Move(CurIndex, NewIndex: Integer);
    function Remove(const Value: Variant): Integer; overload;
    function Remove(const Value: Variant; Direction: TDirection): Integer; overload;
    procedure Pack;
    procedure Reverse;
    procedure Sort; overload;
    procedure Sort(CompareProc: TListCompareMethod); overload;
    procedure TrimExcess;
    property Item[Index: Integer]: Variant read Get write Put; default;
    property Capacity: Integer read GetCapacity write SetCapacity;
    property Count: Integer read GetCount write SetCount;
  end;
```

后面我们会在介绍具体实现类的时候来详细讲解这些操作。

# TAbstractList 类

该类是所有可变类型 List 的基类，它实现了 `IList` 接口上的枚举器，复制和同步等操作。它继承自 `TInterfacedObject`，因此它也继承了接口生存周期管理。它是一个抽象类，您不应该对它进行实例化。

如果您打算实现自己的可变类型 List，那么您应该直接或间接的继承自它。因为在 Hprose 序列化和反序列化时，判断一个类是否是可变类型的 List 是通过判断 `TAbstractList` 是否是这个类的祖先类的方式完成的。

该类上还实现了一个类方法 `Split`。但因为 `TAbstractList` 是抽象类，所以您只能在它的可实例化子类上调用它。该方法的具体用法，我们在下面介绍 `TArrayList` 类时来详细介绍。

# IArrayList 接口

```delphi
  IArrayList = interface(IList)
  ['{0D12803C-6B0B-476B-A9E3-C219BF651BD1}']
  end;
···

该接口继承自 `IList` 接口，并且没有添加任何操作。你可能会觉得这样定义比较奇怪，因为在平时使用时，该接口似乎是没有什么用处的。

这样做的原因是为了在反序列化列表类型数据时，可以通过指定该具体的接口，来反序列化为具体的列表实现类的对象。

`IArrayList` 接口对应 `TArrayList` 实现。

`IHashedList` 接口对应 `THashedList` 实现。

`ICaseInsensitiveArrayList` 接口对应 `TCaseInsensitiveArrayList` 实现。

`ICaseInsensitiveHashedList` 接口对应 `TCaseInsensitiveHashedList` 实现。

如果反序列化时，指定的类型是 `IList` 或者 `IImmutableList` 接口类型，那么反序列化时，会反序列化为 `TArrayList` 实现的具体对象。

关于[[序列化和反序列化]]的内容，我们会在后面具体的章节中在详细介绍。