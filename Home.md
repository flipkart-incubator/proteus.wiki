Proteus : Wiki
===

# Using a LayoutBuilder

A `LayoutBuilder` is used to build views from a [layout](layout) `JsonObject`. To get an instance of a `LayoutBuilder` create a new instance of `LayoutBuilderFactory`. This factory returns singleton instances of different types LayoutBuilders.There are 3 types of builders:

```java
LayoutBuilderFactory layoutBuilderFactory = new LayoutBuilderFactory();
```

* <a href="#slb">SimpleLayoutBuilder</a>
* <a href="#dplb">DataParsingLayoutBuilder</a>
* <a href="#dvlb">DataAndViewParsingLayoutBuilder</a>

## <a name="slb">SimpleLayoutBuilder</a>

```java
// get the instance of the SimpleLayoutBuilder
layoutBuilder = layoutBuilderFactory.getSimpleLayoutBuilder(Context context);
```

## <a name="dplb">DataParsingLayoutBuilder</a>

```java
// get the instance of the SimpleLayoutBuilder
layoutBuilder = layoutBuilderFactory.getDataParsingLayoutBuilder(Context context);
```

## <a name="dvlb">DataAndViewParsingLayoutBuilder</a>

```java
// get the instance of the DataAndViewParsingLayoutBuilder
layoutBuilder = layoutBuilderFactory.getDataAndViewParsingLayoutBuilder(Context context, 
                                                                        JsonObject viewProvider);
```

Here the `viewProvider` contains the set super set of [layouts](layout) which will be used to serve [layouts](layout) for [unknown view types]().