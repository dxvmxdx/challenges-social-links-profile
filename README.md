# social links profile

Frontend Mentor에서 제공하는 [챌린지](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ)를 연습한 프로젝트입니다.  
flexbox를 사용하여 컴포넌트를 화면 정중앙에 배치하였습니다.

## Screenshot

![social links profile screenshot desktop](./social_links_profile_screenshot_desktop.png)
![social links profile screenshot mobile](./social_links_profile_screenshot_mobile.png)

## My process

### Built with

- Semantic HTML5 markup
- CSS variable
- Flexbox
- media query

### What I learned

#### 1. 중앙정렬

```html
<body>
  <!-- 화면 정중앙 -->
  <main>component</main>
</body>
```

```css
body {
  display: flex;
  justify-content: center;
  align-items: center;
  width: 100vw;
  height: 100vh;
}
```

#### 2. `<img>` 요소 이미지 control

```html
<img
  class="profile__avatar"
  src="assets/images/avatar-jessica.jpeg"
  alt="avatar"
/>
```

```css
.profile__avatar {
  border-radius: 50%;
  width: 90px;
  height: 90px;
  object-fit: cover; /* content 사이즈 */
  object-position: center; /* 위치 */
}
```

#### 3. 모바일 반응형 디자인

375px 이하 스타일 지정

```css
@media screen and (max-width: 375px) {
  body {
    padding: 24px;
    font-size: 12px;
  }

  main {
    width: 100%;
  }
}
```
