## Javabom Platform Project Architecture



### 멀티 모듈 설계


v1

```
.
|---javabome-slack
|  ...
|   |__ build.gradle
|
|---javabome-github
|  ...
|   |__ build.gradle
|
|---javabome-redis
|  ...
|   |__ build.gradle
|
|---javabome-web
|  ...
|   |__ build.gradle
|
|---javabome-core
|  ...
|   |__ build.gradle
|
|___ settings.gradle
```


v2

```
.
|---javabome-social
|  ...
|   |__ build.gradle
|
|---javabome-infra
|  ...
|   |__ build.gradle
|
|---javabome-web
|  ...
|   |__ build.gradle
|
|---javabome-common
|  ...
|   |__ build.gradle
|
|---javabome-core
|  ...
|   |__ build.gradle
|
|___ settings.gradle

```