Team Rules<br>
### Branch Name

```bash
[type]/#<github task issue number>
```

### Commit Message

```bash
[type] commit 의 내용을 간단히
```

- Type
    - Feature : 새로운 기능 추가 작업에 대한 type
    - Fix: 기존에 있던 기능에  bug, error 대한 Test 하고 수정본을 올릴 떄
    - Update: 기존에 작성한 코드에 대하여 Refactoring 을 하거나 수정, 삭제 등을 한 작업 커밋
    - Merge: 특정한 변경사항이나 추가 된 것은 없지만 upstream 에 merge를 하기 위한 PR을 생성할 커밋을 할 때

### PR Rule

- Title: Commit message 로 타이틀
- Description: 그 커밋에 대한 코멘트를 자유롭게 남기기

### Github Issue Task

- Title: Commit message 로 타이틀

```bash
ISSUE
Group: client
Type: feature
Detail: add css

TODO
 update css
 update function for oAuth (google & github)

Estimated time
3h
Labels
```