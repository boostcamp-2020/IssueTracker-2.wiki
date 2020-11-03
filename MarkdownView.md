> 2020.11.01 일요일
#### MarkdownView 사용방법
  1. `pod "MarkdownView"`
  2. UIView를 상속받은 MarkdownView 생성
      ```swift
      @IBOutlet weak var markdownView: MyMarkdownView!
      ```
  3. 생성한 markdownView에 데이터 로드
      ```swift
      let text = """
                 ### 타이틀!

                 #### 부제목
                   - 카테고리1
                   - 카테고리2
                     ```swift
                     let a =123   
                     ```
                 """
      markdownView.load(markdown: text)
      ```
  4. 실행결과
    <br>
      <img src="https://i.imgur.com/fIX3Bkz.gif" width=200>

  - reference
    - [MarkdownView GitHub](https://github.com/keitaoouchi/MarkdownView)

<br>