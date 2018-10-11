We encourage contributions to the library. Contributing to **G+Smo**
is very profitable for both, the contributor and the library.

We keep [[a page of ideas of possible contributions|Contributing_ideas]], where 
you could find one that is of your interest toimplement. Nevertheless, 
you are mostly welcome to send your ideas to
[the mailing list](mailto:gismo@ricam.oeaw.ac.at) ([Subscribe](https://list.ricam.oeaw.ac.at/lists/listinfo/gismo)).


## Feedback

Post build and test reports to https://cdash.ricam.oeaw.ac.at.

This is done by
```
$ make Experimental
```

## Code style and formatting

- Use only spaces, no tabs for indentation.
- Use 4 spaces per indentation level.
- Open bracket (iteration, switch, function, etc) at flush left position.
- No indentation inside the namespace, except for a sub-namespace.
- No indentation for access modifiers (public, private, etc) inside classes.

> Note: For CLion there is already a codestyle file in the project.

### Sample code

We use the following convention regarding filenames.

There are the following four types of files in G+Smo.
* `gsFilename.h` file should contain function *declarations*, Doxygen documentation 
and, possibly, definitions of *very short* inline functions

    ```objectivec
    /** @file ... */
    #pragma once
    #include <gsWhereIFindIt/gsWhateverINeed.h>
    
    namespace gismo
    {
    /**
       \brief Here say what this class is and does..
    */
    class GISMO_EXPORT gsMyClass
    {
    public:
        /// Prints "Hello, World!".
        void helloWorld();
    
        /// Returns true.
        inline bool returnTrue()
        { return true; }
    };
    
    /**
       \brief Here say what this class is and does..
    
        \tparam dim The dimention
    */
    template<unsigned dim>
    gsMyTemplatedClass
    {
        /// Function templated w.r.t. dim
        void functionDependingOnDim();
    };
    }// namespace gismo
    
    #ifndef GISMO_BUILD_LIB
    #include GISMO_HPP_HEADER(gsFilename.hpp)
    #endif
    ```

* `gsFilename.cpp` file contains the *definitions* (i.e., the bodies) of the *non-templated* functions declared in `gsFilename.h`

    ```objectivec
    /** @file ... */
    #include <gsWhereIFindIt/gsWhateverINeed.h>
    #include <gsMyFolder/gsFilename.h>
    
    namespace gismo
    {
    void gsMyClass::helloWorld()
    {
      std::cout << "Hello, World!" << std::endl;
    }
    }// namespace gismo
    ```
  
* `gsFilename.hpp` file contains the *definitions* of the *templated* 
functions declared in the `gsFilename.h`

    ```objectivec
    #include <gsMyFolder/gsFilename.h> // Only for syntax highlighting in Qtcreator, as during compilation, this file is included by the gsFilename.h
    namespace gismo
    {
    template<unsigned dim>
    gsMyTemplatedClass<dim>::functionDependingOnDim()
    {
        // code depending on dim
    }
    } // namespace gismo
    ```

* `gsFilename_.cpp` file consists of explicit template instantiations, that are 
explorted to the dynamic library. This is done by a macro so that it is platform 
independent.
    ```objectivec
    /** @file ... */
    #include <gsWhereIFindIt/gsWhateverINeed.h>
    #include <gsMyFolder/gsFilename.hpp>
    namespace gismo
    {
        CLASS_TEMPLATE_INST gsMyTemplatedClass<1> ;
        CLASS_TEMPLATE_INST gsMyTemplatedClass<2> ;
        // ...
    } // namespace gismo
    ```

#### Pitfalls

If your non-templated class has definitions in the `gsMyClass.cpp` file, you need to export it to allow the users call its public functions. This you do by adding `GISMO_EXPORT` in `gsMyClass.h`:
```objectivec
class GISMO_EXPORT gsMyClass
{
void helloWorld();
// etc., as before
};
```

If you forget, you get linking error `undefined reference to gismo::gsMyClass::myFunction()` which is quite hard to figure out in these circumstances.

For templated functions, this keyword is not needed. However, if the templated class is partitioned in `gsMyClass.h` and `gsMyClass.hpp` files, an exported instance has to be added, this is the `gsMyClass_.cpp` file. In this situation the instantization and exporting is done by
```objectivec
#include <gsCore/gsTemplateTools.h>
#include <gsMyModule/gsMyClass.h>
#include <gsMyModule/gsMyClass.hpp>

namespace gismo {
CLASS_TEMPLATE_INST gsMyClass<real_t>;
}
```

The export attribute is now hidden in `CLASS_TEMPLATE_INST`.

```objectivec
namespace gismo
{

template<class T, class KnotVectorType >
class gsBSplineBasis : public gsBasis<T>
{
public:
    typedef gsBasis<T> Base;

public:

    gsBSplineBasis() : Base()
    {

    }

    gsBSplineBasis( const KnotVectorType & KV, int p) : m_p(p), m_knots(KV)
    {
        if( ! check()  )
            gsWarn << "Warning: Insconsistent "<< *this<< "\n";

        m_knots.set_degree(p);
    }
}; //end class

}// end namespace gismo
```

* Style settings for QtCreator, see http://doc.qt.io/qtcreator/creator-code-style-settings.html

* Style settings for Visual Studio, see https://docs.microsoft.com/en-us/visualstudio/ide/reference/options-text-editor-c-cpp-formatting?view=vs-2017

  Open the Text Editor options. (Tools / Options / Text Editor). Expand "All Languages" and then click "Tabs". Set the "Tab size" to 4 and check "Insert spaces". Click OK.

* Style settings for **emacs**:  Put this into your `.emacs` file:
```
(defun gismo-indent-setup ()
  (setq c-default-style "bsd"
        c-basic-offset   4
        c++-basic-offset 4
        c-indent-level   4
        c++-indent-level 4
        tab-width        4
        inline-open      0
        indent-tabs-mode nil
        substatement-open 0
	)
  (c-set-offset 'innamespace '0)
  (c-set-offset 'member-init-intro '0)
  (c-set-offset 'inline-open '0)
)

(add-hook 'c-mode-hook          'gismo-indent-setup)
(add-hook 'c++-mode-hook        'gismo-indent-setup)
```

* Style setting for **vim**: Put this into your `.vimrc` file:
```
set expandtab
set shiftwidth=4
set softtabstop=4
```

<!--
* Style setting for CLion:
```xml
<code_scheme name="Gismo Style" version="173">
  <Objective-C>
    <option name="INDENT_NAMESPACE_MEMBERS" value="0" />
    <option name="KEEP_STRUCTURES_IN_ONE_LINE" value="true" />
    <option name="NAMESPACE_BRACE_PLACEMENT" value="2" />
    <option name="METHOD_BRACE_PLACEMENT" value="2" />
    <option name="FUNCTION_BRACE_PLACEMENT" value="2" />
    <option name="BLOCK_BRACE_PLACEMENT" value="2" />
    <option name="FUNCTION_PARAMETERS_WRAP" value="5" />
    <option name="FUNCTION_PARAMETERS_ALIGN_MULTILINE_PARS" value="true" />
    <option name="FUNCTION_CALL_ARGUMENTS_WRAP" value="5" />
    <option name="FUNCTION_CALL_ARGUMENTS_ALIGN_MULTILINE_PARS" value="true" />
    <option name="TEMPLATE_CALL_ARGUMENTS_WRAP" value="5" />
    <option name="TEMPLATE_CALL_ARGUMENTS_ALIGN_MULTILINE" value="true" />
    <option name="CLASS_CONSTRUCTOR_INIT_LIST_NEW_LINE_BEFORE_COLON" value="1" />
    <option name="ALIGN_INIT_LIST_IN_COLUMNS" value="false" />
    <option name="SPACE_WITHIN_EMPTY_BRACES" value="true" />
    <option name="SPACE_BEFORE_SUPERCLASS_COLON" value="false" />
    <option name="SPACE_BEFORE_PROTOCOLS_BRACKETS" value="false" />
    <option name="SPACE_BEFORE_POINTER_IN_DECLARATION" value="false" />
    <option name="SPACE_AFTER_POINTER_IN_DECLARATION" value="true" />
    <option name="SPACE_AFTER_REFERENCE_IN_DECLARATION" value="true" />
  </Objective-C>
  <Objective-C-extensions>
    <file>
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Import" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Macro" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Typedef" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Enum" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Constant" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Global" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Struct" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="FunctionPredecl" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Function" />
    </file>
    <class>
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Property" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="Synthesize" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="InitMethod" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="StaticMethod" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="InstanceMethod" />
      <option name="com.jetbrains.cidr.lang.util.OCDeclarationKind" value="DeallocMethod" />
    </class>
    <extensions>
      <pair source="cpp" header="h" fileNamingConvention="NONE" />
      <pair source="c" header="h" fileNamingConvention="NONE" />
    </extensions>
  </Objective-C-extensions>
  <codeStyleSettings language="ObjectiveC">
    <option name="KEEP_BLANK_LINES_IN_DECLARATIONS" value="1" />
    <option name="KEEP_BLANK_LINES_BEFORE_RBRACE" value="1" />
    <option name="BLANK_LINES_BEFORE_IMPORTS" value="0" />
    <option name="BLANK_LINES_AFTER_IMPORTS" value="0" />
    <option name="BLANK_LINES_AROUND_CLASS" value="0" />
    <option name="BLANK_LINES_AROUND_FIELD" value="1" />
    <option name="BLANK_LINES_AROUND_METHOD" value="0" />
    <option name="BLANK_LINES_AROUND_METHOD_IN_INTERFACE" value="0" />
    <option name="BRACE_STYLE" value="5" />
    <option name="CLASS_BRACE_STYLE" value="2" />
    <option name="ELSE_ON_NEW_LINE" value="true" />
    <option name="WHILE_ON_NEW_LINE" value="true" />
    <option name="CATCH_ON_NEW_LINE" value="true" />
    <option name="ALIGN_MULTILINE_CHAINED_METHODS" value="true" />
    <option name="ALIGN_MULTILINE_BINARY_OPERATION" value="false" />
    <option name="METHOD_CALL_CHAIN_WRAP" value="1" />
    <option name="BINARY_OPERATION_SIGN_ON_NEXT_LINE" value="true" />
    <option name="FOR_STATEMENT_WRAP" value="1" />
    <option name="ASSIGNMENT_WRAP" value="1" />
    <indentOptions>
      <option name="CONTINUATION_INDENT_SIZE" value="4" />
    </indentOptions>
  </codeStyleSettings>
</code_scheme>
```
-->
