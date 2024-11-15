- Classnames are in Upper-case prepended with a `C`, like `CWorld`.
- Interfaces are in Upper-case prepended with a `I`, like `IRenderer`.
- Function/Method names are in Pascal style, like `MyFunction`.
- Class member values are prepended with a `m_`, like `m_Gravity`.
- Pointer variables are prepended with `p`, like `m_pPlayerEntity`.
- Struct member values are in camelCase, like '`normalVector`'.
- Getters/Setters are only needed if some logic has to be performed.
to get/set a value of an instance. 
- if-blocks always use `{}`, like:
```c++
if ( didCollide ) {
    explode();
}   
```
even if it is just a single expression following the if. 
- File Global variables are prepended with '`g_`' and declared as `static`.
- Compilation Unit Global variables are prepended with '`g_`' (and referenced with explicit
`extern` in other files.
- Initialize objects with `{}`, when it makes sense. 0-initialization also shows intent and
most of the time this is what one wants. But sometimes it also makes sense to just reserve the
memory and not init it with anything!
- Filenames are lowercase.
- Filenames should be prefixed with the domain they belong to (if applicable), for example `r_gl.cpp`,
Files that belong to the game are prefixed with `g_*`.
which is the Render implementation for the OpenGL backend. 
- `public` must come before `private`, so that the interface is immediately clear to the person who wants to
use the class.
- Class members must be listed as:
```c++
GLBatch*			m_ModelBatch;
std::vector<GLBatchDrawCmd>     m_ModelDrawCmds;
GLBatch*			m_ImPrimitiveBatch;	
std::vector<GLBatchDrawCmd>     m_PrimitiveDrawCmds;
GLBatch*			m_ImPrimitiveBatchIndexed;
std::vector<GLBatchDrawCmd>	m_PrimitiveIndexdDrawCmds;
```
and not
```c++
GLBatch* m_ModelBatch;
std::vector<GLBatchDrawCmd> m_ModelDrawCmds;
GLBatch* m_ImPrimitiveBatch;	
std::vector<GLBatchDrawCmd> m_PrimitiveDrawCmds;
GLBatch* m_ImPrimitiveBatchIndexed;
std::vector<GLBatchDrawCmd> m_PrimitiveIndexdDrawCmds;
```