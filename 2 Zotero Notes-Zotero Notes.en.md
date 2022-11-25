# Notes on Zotero

In addition to creating master notes described above, you can also create ordinary notes. Ordinary notes are divided into two types:

*   Independent notes. There is no parent entry, which can be seen in the main interface library view without expanding.
*   Entry notes. It has a parent item, which can be seen by expanding under a certain document.

## Create notes

There are many ways to create notes:

1.  In the Zotero main interface, select New Notes = > New Independent Notes/Add Sub-notes in the toolbar at the top of the center; You can create child notes only when an entry is selected.

![](./assets/1662107282932-29e0d5f6-8a4f-4d36-abf0-c12b78456383.png)

2.  In the main interface, select the item and create the item sub-note from the right-click menu;

![](./assets/1662107282722-45ce9889-81e8-4517-968c-e4d535482f89.png)

3.  In PDF reader, the '+' button in the upper right corner of the right note bar can create entry sub-notes;

![](./assets/1662107282664-979230bd-9a7c-431a-9b0a-368cd58b8d14.png)

4.  In the PDF reader, the yellow flower button in the upper right corner of each comment in the left comment bar, see[4.3 Create Quick Note from Annotation/Quick Note from Annotation](https://zotero.yuque.com/books/share/f3fe159f-956c-4f10-ade3-c87559cacb60/pavzsz)

![](./assets/1662107282661-de60feaa-eaad-4781-85cd-4a15538daeeb.png)

5.  Some Better Notes note templates may create notes.

## Export notes

Zotero provides a feature for exporting notes as markdown, but images and many formats are not processed.<br />It is recommended to use the export functionality provided by Better Notes, which can export single or multiple notes as markdown files, copy them to a rich text editor (such as OneNote, Word) through the clipboard, or export them as PDF, and support automatic synchronization of changes (Zotero = > External Export Directory). For export, see[4.8 Note Export/Export](https://zotero.yuque.com/books/share/f3fe159f-956c-4f10-ade3-c87559cacb60/nxlngg); For details on synchronization, see[4.9 Note Sync/Sycn](https://zotero.yuque.com/books/share/f3fe159f-956c-4f10-ade3-c87559cacb60/aid2c3).<br />![](./assets/1662107283016-aac5e05c-f191-4f85-8220-2afcdcf309ed.png)&#x20;
You can export notes in three ways:&#x20;


1.  In the main interface, select one or more note entries, and pass "Export Notes and Item Sub-notes" or "Export Multiple Notes" in the right-click menu;

![](./assets/1662107283502-9da68282-4a8e-42f1-b39b-bdbfd950ff42.png)

2.  In the note editor, the toolbar export button in the upper right corner;

![](./assets/1662107284338-80ba60e0-ae55-4d06-9d48-ff847ed693f6.png)

3.  (Not recommended) In the main interface, use Zotero's own note export function through the right-click menu.

# About Zotero Note Editor

## Comparison of common editors

There are three common editors:

*   Plain text editor. For example, notepad, vim, notepad + +, sublime and so on.
*   markdown editor. Write content in plain text (markdown source code) and render the formatted document. This kind of editor is the mainstream of note-taking software, including Obsidian, LogSeq, Typora and so on. The advantage is that you don't have to bother with the format, so you can concentrate on the content. The defect is that the source code of notes in md form is poorly readable and inconvenient to share.
*   Rich text editor (or markup language editor). The advantage is that what you see and what you get are consistent, and there is no threshold for use and learning. Such as MS OneNote, MS Word, etc.

## Get to know Zotero note editor

The Zotero note editor has changed considerably since version 6. 0. The current editor is based on ProseMirror, which is a rich text editor. Therefore, for users who don't like markdown code form or are used to Word-like editing, there is almost no learning cost. Just like Word, note formatting options such as highlighting, title, bold, etc. are on the top toolbar.<br />At the same time, the Zotero note editor supports many markdown syntax, which converts markdown into corresponding format in a way similar to Obsidian real-time editing mode. For example, you can use # to write a title, or > to insert a reference format.<br />Better Notes adds a number of other features and syntax support to the note editor. Zotero 6.14 + has built-in support for LaTex. Perhaps the most important one is support for LaTeX. In the upper menu bar, click the TEX button or the shortcut key Ctrl/+ '/' to switch between edit mode and preview mode ~ ~.

> 💡, please Note that the "Note" mentioned in this document is different from the highlighted, boxed and other annotations in PDF attachments. Please pay attention to the distinction

## Using the Note Editor

In Zotero, you can use the note editor everywhere:

1.  In the main interface, select a note, and a note editor will open on the right;
2.  In the built-in PDF reader, notes can be opened in the note bar on the right;
3.  In the workspace of Better Notes, there are two columns: main notes and preview notes;
4.  Double-click the note entry in the main interface, or click the '...' button in the upper right corner of any note editor to open notes in a separate window.

## Note-taking function

![](./assets/1662107284715-ef6967fe-8d17-4d20-8a00-46e557b8a0a9.png)

About shortcut keys: Ctrl key corresponds to the command key in MacOS.

| **Name** | **Functional position** | **markdown syntax** | **Shortcut key** | **Effect**&#x20;
\-----&#x20;
Title&#x20;
![image.png](./assets/1662205985904-cbcfed0a-34a8-4f14-8cd4-b904461cc052.png)1-6 # + Spaces Ctrl + Shift + {1-6} Set 1-6 Heads&#x20;
Thickening&#x20;
![image.png](./assets/1662205988141-e3f71c29-fd1f-4fc3-ae32-e65e81fbcbf8.png)-Select text Ctrl + B**test**&#x20;
Italic&#x20;
![image.png](./assets/1662205989869-2c7d8821-314c-49cf-9451-3e2aea412a06.png)-Select text Ctrl + I*test*&#x20;
Underline&#x20;
![image.png](./assets/1662205991863-55b0a7b9-35af-4dbd-90d0-abbce9ae7728.png)-Select text Ctrl + U test&#x20;
Superscript&#x20;
![image.png](./assets/1662205993604-7628ebf5-0a62-4781-8dd9-23c6cc25ed87.png)--test1&#x20;
Subscript&#x20;
![image.png](./assets/1662206002669-f989a3ed-ae0a-4f23-b288-4b9f11139727.png)--test1&#x20;
Quote&#x20;
![image.png](./assets/1662206004277-c5faf87b-3f78-4010-8250-e82e3df18ec4.png)'>' + Spaces-> test

&#x20;
Single line (within line)-'&#x20;
`'+文本+'`'-`test`&#x20;
Single line&#x20;
![image.png](./assets/1662206007637-1107b230-22b4-493e-bbcc-d42b0ed92352.png)3 '`'+回车 | - | `&#x20;
test&#x20;


     |
    | 项目符号（无序列表） | ![image.png](./assets/1662206010066-ed362058-0e4c-4f27-9b1d-efa881361da3.png) | '-'+空格 | - | <br />- test<br /> |
    | 编号（有序列表） | ![image.png](./assets/1662206011560-3c3f7a4d-d89c-420c-bbf4-0b31f860f7e8.png) | 数字序号+'.'+空格 | - | <br />1. test<br /> |
    | 表格 | 右键插入或参见自定义表格 | - | - | 表格 |
    | 高亮颜色 | ![image.png](./assets/1662206043617-4e841258-eea3-4a3c-9984-72f123361a3b.png) | - | - | test |
    | 清除格式 | ![image.png](./assets/1662206048157-e5c1b550-4f02-4a6e-a51c-5d9d3e1f7fb7.png) | - | - | 

     |
    | 插入链接 | ![image.png](./assets/1662206052333-9b7c8eba-db53-470d-af38-dae46102adcd.png) | - | - | 

     |
    | 插入文献 | ![image.png](./assets/1662206056648-bcf63930-9237-4b32-8ff5-826285587b68.png) | - | - | 

     |
    | 搜索 | ![image.png](./assets/1662206061293-e98eabef-591c-44c2-87cc-ebe3801daa5c.png) | - | Ctrl+F | 

     |
    | 公式 | - | 一对'$'或'$$' | - | 

     |
    | 插入引文 | ![image.png](./assets/1662206066506-40055380-09be-4cef-bbd6-9bdbd9f7169a.png) |
    | 切换编辑/预览公式（在插件v0.7.0及以后被弃用） | ![image.png](./assets/1662206431019-1222b886-54e7-436f-b0af-041c22abe96c.png) | - | ~~Ctrl+'/'~~ | <br /> |
    | 打开工作区 | ![image.png](./assets/1662206393239-f77b0d5f-ccb3-43fc-b601-33af2ec080af.png) |
    | 打开笔记的父PDF（仅工作区预览） | ![image.png](./assets/1662206174755-70fa8bd5-99dc-4411-a623-8a13adfb6955.png) |  |  |  |
    | 导出笔记 | ![image.png](./assets/1662206374539-138a1a2b-1e05-4558-b451-ca06800d542c.png) |
    | 缩起预览（仅工作区预览） | ![image.png](./assets/1662206170673-5829cccc-cb08-4877-ba2c-20b6795ab53b.png) |  |  |  |
    | 添加双链 | ![image.png](./assets/1662206181466-7235b312-6e8b-4727-b836-6c3f6545bd77.png) |
    | 刷新编辑器 | 右侧![image.png](./assets/1662205934281-3a930450-5759-43a5-b89f-cccee3032985.png)下拉菜单 | - | - |  |
    | 复制链接 | 右侧![image.png](./assets/1662205934281-3a930450-5759-43a5-b89f-cccee3032985.png)下拉菜单 | - | - |  |
    | 复制当前行链接 | 右侧![image.png](./assets/1662205934281-3a930450-5759-43a5-b89f-cccee3032985.png)下拉菜单 | - | - |  |

    笔记编辑器中的部分功能将在接下来的文档中详细介绍。
