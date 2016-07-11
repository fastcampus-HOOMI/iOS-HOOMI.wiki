
## 🌵 메인화면
#### MainTableView

## 🌵 회원가입
#### SignUpPage

## 🐙 이력서 상세화면
#### DetailResume

## 🐙 이력서 쓰기 화면
#### DetailResume

## 🍒 마이페이지
#### MyPage

***

# 스토리보드 이동 시

#### 예시 코드

```
UIStoryboard *storyBoard = [UIStoryboard storyboardWithName:@"Uma" bundle:nil];
MainTableViewController *mainViewController = [storyBoard instantiateViewControllerWithIdentifier:@"MainTableView"];

[[UIApplication sharedApplication].keyWindow setRootViewController:mainViewController];
// 모달로 띄울 경우
[self presentViewController:mainViewController animated:YES completion:nil];
// 푸쉬
[self.navigationController pushViewController:mainViewController animated:YES];

```