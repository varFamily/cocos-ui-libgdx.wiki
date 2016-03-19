##使用篇

首先下载cocostudio最新版， 把编辑下的使用 拖动改变缩放 改为 拖动改变大小
![](https://github.com/tianqiujie/cocostudio-ui-for-libgdx/blob/master/docs/screenshut_3.png)

###1.创建
      //如果使用textureAltas,那么就传入
      //TextureAtlas gui = new TextureAtlas(Gdx.files.internal("ui/gui.txt"));
      
      FileHandle defaultFont = Gdx.files.internal("demo/FangZhengZhunYuan_GBK.TTF");

        CocoStudioUIEditor editor = new CocoStudioUIEditor(
            Gdx.files.internal("MainScene.json"), /*如果是textureAltas，这个地方就填入 gui*/null, null, defaultFont,
            null);

        Group group = editor.createGroup();
        stage.addActor(group);

###2.获取控件
      Actor login = editer.findActor("login");//根据控件名字查找

### 3.添加监听
     login.addListener(new ClickListener() {
			@Override
			public void clicked(InputEvent event, float x, float y) {

				System.out.println("click LOGIN");
				super.clicked(event, x, y);
			}
		});
