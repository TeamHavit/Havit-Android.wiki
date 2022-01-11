## 1. 기본

기본적으로 공식문서인 [Kotlin Coding Conventions](https://kotlinlang.org/docs/coding-conventions.html)과 [Kotlin style guide](https://kotlinlang.org/docs/coding-conventions.html)를 준수한다.

### 1.1. 안드로이드 스튜디오

안드로이드 스튜디오의 `Optimize imports` 기능과 `Reformat Code` 기능을 이용한다.

- `Optimize imports` `(Ctrl+Alt+O)` : 사용하지 않는 Class를 import하고 있는 경우 제거해준다.
- `Reformat Code` `(Ctrl+Alt+L)` : 코드의 Kotlin Style Guide를 적용하여 Code를 Reformat한다.

<br/>

## 2. Resource Naming Convention

### 2.1. ID

`<WHAT>_<DESCRIPTION>` 방식으로 사용한다.

| View                 | Prefix  |
| -------------------- | ------- |
| TextView             | `tv_`   |
| ImageView            | `iv_`   |
| EditText             | `et_`   |
| Button, ImageButton  | `btn_`  |
| Toolbar              | `tb_`   |
| ConstraintLayout     | `cl_`   |
| LinearLayout         | `ll_`   |
| BottomNavigationView | `bnv_`  |
| Menu                 | `menu_` |

- custom view의 경우 prefix에 `custom_` 를 추가한다.

<br/>

### 2.2. Layout

`<WHAT>_<WHERE>` 방식으로 사용한다.

| View       | Prefix      |
| ---------- | ----------- |
| Activity   | `activity_` |
| Fragment   | `fragment_` |
| Dialog     | `dialog_`   |
| CustomView | `view_`     |
| Item       | `item_`     |

- 예시

  ```
  SignInActivity.kt → activity_sign_in.xml
  
  CustomCalendarView.kt → view_custom_calendar.xml
  ```

<br/>

### 2.3. Drawable

`<WHAT>_<DESCRIPTION>` 방식으로 사용한다.

| View       | Prefix                             |
| ---------- | ---------------------------------- |
| Icon       | `ic_`                              |
| Image      | `img_`                             |
| Background | `bg_`                              |
| Shape      | `<shame>_<color>_<radius>_<value>` |

- 예시

  ```
  ic_error.xml
  rectangle_yellow_radius_20.xml
  ```

<br/>

### 2.4. Menu

`menu_` 방식으로 사용한다.

<br/>

### 2.5. Color

- style guide의 이름을 사용한다.

<br/>

### 2.6. String

`<WHERE/WHAT>_<DESCRIPTION>` 방식을 사용한다.

<br/>

### 2.7. Style

`<WHAT><DESCRIPTION>Style` 방식을 사용한다.

- 예시

  ```xml
  <style name="LoginEditTextStyle"/>
  <style name="MainDialogStyle"/>
  ```

<br/>

### 2.8. Navigation

`nav_<ACTIVITY>` 방식으로 사용한다.

<br/>

## 3. 함수명

- `<DO><WHAT>` 방식을 사용한다.
- CRUD에 따른 함수명
  - Create - `create<WHAT>`
  - Read - return 값이 있는 경우 : `get<WHAT>`, 없는 경우 : `fetch<WHAT>`
  - Update - `update<WHAT>`
  - Delete - `delete<WHAT>`

<br/>

## 4. 변수명

- Boolean Type은 앞에 `is` 또는 `has`를 붙인다.
- 약자로 줄여쓰지 않는다.
- const 변수는 Upper snake case로 한다.

<br/>

## 5. 클래스, 인터페이스명

- `<CONTENT><TYPE>` 방식을 사용한다.
- 예시 : `UserData`, `UserRepository`

