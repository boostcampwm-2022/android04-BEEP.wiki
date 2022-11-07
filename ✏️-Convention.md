<h2 data-renderer-start-pos="1" style="margin: 0px; padding: 0px; font-style: normal; color: rgb(23, 43, 77); letter-spacing: -0.008em; font-size: 1.42857em; line-height: 1.2; font-weight: 500; text-transform: none; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">안드로이드 리소스 네이밍</h2><p data-renderer-start-pos="16" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 14px; line-height: 1.714; font-weight: 400; letter-spacing: -0.005em; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://github.com/PRNDcompany/android-style-guide/blob/master/Resource.md" title="https://github.com/PRNDcompany/android-style-guide/blob/master/Resource.md" data-renderer-mark="true" class="css-1rn59kg" style="color: var(--ds-link, #0052CC); text-decoration: none;">참고 링크</a></p><hr style="border: none; background-color: var(--ds-border, rgba(9, 30, 66, 0.08)); margin: 1.714em 0px; height: 2px; border-radius: 1px; clear: both; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><blockquote style="margin: 0.75rem 0px 0px; color: rgb(23, 43, 77); border-top: none; border-right: none; border-bottom: none; border-left: 2px solid var(--ds-border, #DFE1E6); border-image: initial; padding: 10px 20px 10px 16px; box-sizing: border-box; clear: both; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p data-renderer-start-pos="25" style="margin: 0px; padding: 0px; display: block; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">기본적인 형태는 snake case로 진행을 한다.</p></blockquote><h3 data-renderer-start-pos="56" style="margin: 2em 0px 0px; padding: 0px; font-size: 1.14286em; line-height: 1.25; font-weight: 600; letter-spacing: -0.006em; font-style: normal; color: rgb(23, 43, 77); text-transform: none; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Layout</h3><div class="pm-table-container " data-layout="default" style="margin: 0px auto 16px; padding: 0px; position: relative; box-sizing: border-box; clear: both; z-index: 0; transition: all 0.1s linear 0s; display: flex; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial; width: inherit;"><div class="pm-table-wrapper" style="margin: 0px; padding: 0px; overflow-x: auto;">

Prefix | 설명
-- | --
activity_ | Activity에서 쓰이는 layout
fragment_ | Fragment에서 쓰이는 layout
dialog_ | Dialog에서 쓰이는 layout
view_ | CustomView에서 쓰이는 layout
item_ | RecyclerView, GridView, ListView등에서 ViewHolder에 쓰이는 layout
layout_ | <include/>로 재사용되는 공통의 layout

</div></div><p data-renderer-start-pos="1024" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 14px; line-height: 1.714; font-weight: 400; letter-spacing: -0.005em; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><strong data-renderer-mark="true">예시</strong></p><ul class="ak-ul" data-indent-level="1" style="margin: 12px 0px 0px; padding: 0px 0px 0px 24px; box-sizing: border-box; list-style-type: disc; display: flow-root; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><p data-renderer-start-pos="1030" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">btn_call_normal.png</code>: 전화걸기 버튼 이미지</p></li><li style="margin-top: 4px;"><p data-renderer-start-pos="1066" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">btn_call_pressed.png</code>: 전화걸기 버튼 눌렸을때의 이미지</p></li><li style="margin-top: 4px;"><p data-renderer-start-pos="1109" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">btn_call.xml</code>: 전화걸기 버튼 이미지의 selector xml</p></li><li style="margin-top: 4px;"><p data-renderer-start-pos="1152" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">ic_dealer_gift.png</code>: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지</p></li><li style="margin-top: 4px;"><p data-renderer-start-pos="1203" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">img_splash_chart.png</code>: 스플래시 화면에서 보여지는 차트 이미지</p></li></ul><h3 data-renderer-start-pos="1250" style="margin: 2em 0px 0px; padding: 0px; font-size: 1.14286em; line-height: 1.25; font-weight: 600; letter-spacing: -0.006em; font-style: normal; color: rgb(23, 43, 77); text-transform: none; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">String</h3><ul class="ak-ul" data-indent-level="1" style="margin: 12px 0px 0px; padding: 0px 0px 0px 24px; box-sizing: border-box; list-style-type: disc; display: flow-root; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><p data-renderer-start-pos="1260" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;"><code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">&lt;WHERE&gt;_&lt;DESCRIPTION&gt;</code></p></li><li style="margin-top: 4px;"><p data-renderer-start-pos="1285" style="margin: 0px; padding: 0px; font-size: 1em; line-height: 1.714; font-weight: normal; letter-spacing: -0.005em;">공통되는 곳은 <code class="code css-1xivnph" data-renderer-mark="true" style="font-family: SFMono-Medium, &quot;SF Mono&quot;, &quot;Segoe UI Mono&quot;, &quot;Roboto Mono&quot;, &quot;Ubuntu Mono&quot;, Menlo, Consolas, Courier, monospace; font-size: 0.875em; font-weight: normal; background-color: var(--ds--code--bg-color,var(--ds-background-neutral, #F4F5F7)); color: var(--ds-text, #172B4D); border: 1px none rgb(204, 204, 204); border-radius: 3px; display: inline; padding: 2px 0.5ch; white-space: pre-wrap; overflow-wrap: break-word; overflow: auto; -webkit-box-decoration-break: clone; background-image: initial; background-position: initial; background-size: initial; background-repeat: initial; background-attachment: initial; background-origin: initial; background-clip: initial; line-height: 1.33333; --ds--code--bg-color:var(--ds-background-neutral, rgba(9, 30, 66, 0.08));">all_&lt;DESCRIPTION&gt;</code></p></li></ul><h2 data-renderer-start-pos="1314" style="margin: 1.8em 0px 0px; padding: 0px; font-style: normal; color: rgb(23, 43, 77); letter-spacing: -0.008em; font-size: 1.42857em; line-height: 1.2; font-weight: 500; text-transform: none; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">코틀린 컨벤션</h2><hr style="border: none; background-color: var(--ds-border, rgba(9, 30, 66, 0.08)); margin: 1.714em 0px; height: 2px; border-radius: 1px; clear: both; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-size: 14px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><p data-renderer-start-pos="1324" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 14px; line-height: 1.714; font-weight: 400; letter-spacing: -0.005em; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"> </p><p data-renderer-start-pos="1326" style="margin: 0.75rem 0px 0px; padding: 0px; font-size: 14px; line-height: 1.714; font-weight: 400; letter-spacing: -0.005em; color: rgb(23, 43, 77); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, Oxygen, Ubuntu, &quot;Fira Sans&quot;, &quot;Droid Sans&quot;, &quot;Helvetica Neue&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: pre-wrap; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgba(235, 236, 240, 0.196); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><a href="https://developer.android.com/kotlin/style-guide?hl=ko" title="https://developer.android.com/kotlin/style-guide?hl=ko" data-renderer-mark="true" class="css-1rn59kg" style="color: var(--ds-link, #0052CC); text-decoration: none;">참고</a></p>안드로이드 리소스 네이밍
[참고 링크](https://github.com/PRNDcompany/android-style-guide/blob/master/Resource.md)

기본적인 형태는 snake case로 진행을 한다.

Layout
Prefix

설명

activity_

Activity에서 쓰이는 layout

fragment_

Fragment에서 쓰이는 layout

dialog_

Dialog에서 쓰이는 layout

view_

CustomView에서 쓰이는 layout

item_

RecyclerView, GridView, ListView등에서 ViewHolder에 쓰이는 layout

layout_

<include/>로 재사용되는 공통의 layout

ID
View

Prefix

TextView

tv_

ImageView

iv_

CheckBox

cb_

RecyclerView

rv_

EditText

et_

ProgressBar

pb_

FrameLayout

fl_

NestedScrollView

nsv_

Space

space_

Switch

switch

AbcDeFgh

adf_

Abcdef

abcdef_

MyCustomView

my_custom_view

YourView

your_view

Drawable
<WHAT>(_<WHERE>)_<DESCRIPTION>(_<SIZE>)

이미지가 여러군데에서 활용될 경우, <WHERE>는 생략 가능하다.

이미지의 크기가 1개밖에 없는 경우, <SIZE>는 생략 가능하다.

btn_

버튼으로 쓰이는 이미지

ic_

버튼이 아닌 화면에 보여지는 이미지

bg_

버튼이 아닌 화면에 보여지는 이미지

img_

실제사진이거나 아이콘형태가 아닌 일러스트형태의 이미지

div_

divider로 활용되는 이미지

예시

btn_call_normal.png: 전화걸기 버튼 이미지

btn_call_pressed.png: 전화걸기 버튼 눌렸을때의 이미지

btn_call.xml: 전화걸기 버튼 이미지의 selector xml

ic_dealer_gift.png: 딜러가 보내준 기프티콘을 보여줄때 표시되는 이미지

img_splash_chart.png: 스플래시 화면에서 보여지는 차트 이미지

String
<WHERE>_<DESCRIPTION>

공통되는 곳은 all_<DESCRIPTION>

코틀린 컨벤션
 

[참고](https://developer.android.com/kotlin/style-guide?hl=ko)