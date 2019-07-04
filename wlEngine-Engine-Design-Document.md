# wlEngine Engine Design Document
Note: the engine is currently under development, the document tends to explain in a macro perspective.
## Naming Convention
### 1.GameObject and Entity
current `Entity` is sharing the same meaning as `GameObject`. They are forming the Parent-Child relationship with `Scene`. `GameObject` is capable of holding any `Component` Object. However, `GameObject` is not responsible for updating its components. (Of course you are not limited to update them if you want)