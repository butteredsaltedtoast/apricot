# i need a list of ap classroom selectors

| element | selector | what/why/notes |
| ------- | -------- | ----- |
| mcq option            | `.lrn-mcq-option`                             | an mcq option |
| frq word count footer | `.lrn-toolbar-footer`                         | need !important because selector is too specific... |
| question nav button   | `.question-navigator-button`                  | click to toggle list, question x of y in aria label. open when aria-expanded |
| question nav popup    | `.bluebook-popover`                           | closed when popover--closed |
| nav arrow icon        | `[data-test-id="question_navigator_arrow"]`   | icon only |
| back button           | `[data-test-id="back-button"]`                | back to prev question, hotkey! |
| next button           | `[data-test-id="next-button"]`                | next question, hotkey! review page on last q |
| nav container         | `[data-test-id="navigation-container"]`       | wraps back/next |
| navigator item        | `[data-test-id="review-question-button"]`     | one per q in popup AND on review page |
| unanswered item       | `[data-test-id="review-question-button"][aria-label^="unanswered"]`   | answered ones instead start with "answered" |
| current item          | `[data-test-id="review-question-button"][aria-label*="current"]`      | also has [data-test-id="current_question"] pin svg |
| flagged item          | `[data-test-id="review-question-button"][aria-label*="marked for review"]`    | also has [data-test-id="for_review"] flag svg |
| mark for review       | `[data-cy="mark-for-review-button"]`          | flag hotkey! flagged when aria-pressed |
| question toolbar      | `.question-toolbar-container`                 | top bar with question number and flag |
| question number       | `[data-test-id="question-number"]`            | the question number. top of question. |
| question widget       | `[data-lrn-widget-type="question"]`           | one per q, all in dom at once?! only current visible though. container id just a uuid. |
| passage column        | `[data-lrn-widget-type="feature"]`            | left side aria-label "passage, image or other source content." width is set inline to 50% |
| two column wrapper    | `.two-columns-wrapper`                        | passage and question columns |
| shared passage        | `.lrn_sharedpassage`                          | passage widget |
| passage text          | `.passage`                                    | contains paragraphs |
| passage paragraph     | `.passage_para`                               | reading ruler and font size target |
| attribution           | `.attribution`                                | source line |
| crossout button       | `[data-cy="crossout-question-toggle"]`        | strikethrough hotkey! aria-label "Cross-out option B" gives the letter! |
| crossout icon         | `[data-test-id="mcqRadioCrossout"]`           | paths have hardcoded fill so will have to override in css |
| answer options region | `[aria-label^="Answer Options"]`              | label says which answer choices are crossed out |
| mcq radio             | `.lrn-input`                                  | value i1, i2, i3.. etc in order |
| player container      | `[data-cy="bluebook-player"]`                 | wraps the whole assignment thing |
| header                | `[data-cy="header"]`                          | top bar w aria-label "Bluebook Controls" |
| assignment title      | `[data-cy="header"] h1`                       | assignment name |
| middle                | `[data-cy="middle"]`                          | main content area between header and footer |
| footer                | `[data-cy="footer"]`                          | bottom bar with logo and navigation |
| logo                  | `[data-cy="apc-logo"]`                        | ap classroom logo |
| main background       | `#learnosity_assess`                          | white bg, main theming!! |
| learnosity text       | `.lrn`                                        | color #333 needs overriding |