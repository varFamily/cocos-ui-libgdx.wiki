##使用篇

首先下载cocostudio最新版， 把编辑下的使用 拖动改变缩放 改为 拖动改变大小
![](https://github.com/tianqiujie/cocostudio-ui-for-libgdx/blob/master/docs/screenshut_3.png)

###1.创建

      FileHandle defaultFont = Gdx.files
            .internal("demo/FangZhengZhunYuan_GBK.TTF");

        CocoStudioUIEditor editor = new CocoStudioUIEditor(
            Gdx.files.internal("MainScene.json"), null, null, defaultFont,
            null);

        Group group = editor.createGroup();
        stage.addActor(group);