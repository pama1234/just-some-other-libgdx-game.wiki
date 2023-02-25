# 画图方法

[返回目录](GetStarted)

## How to draw

[back](GetStarted#tutorial)

可参考[Processing的参考页面](https://processing.org/reference)

画一个跟随鼠标的圆，感受四种圆的差异所在

```java
public class Screen0099 extends ScreenCore2D{
  @Override
  public void setup() {
    noFill();
  }
  @Override
  public void update() {}
  @Override
  public void display() {
    circle(mouse.ox,mouse.oy,4);
    circle(mouse.ox,mouse.oy,u);
  }
  @Override
  public void displayWithCam() {
    circle(mouse.x,mouse.y,4);
    circle(mouse.x,mouse.y,u);
  }
  @Override
  public void frameResized() {}
  @Override
  public void dispose() {
    super.dispose();
  }
}
```

使用Graphics进行“实时或程序加载时”的材质绘制

```java
public class Screen0098 extends ScreenCore2D{
  Graphics g;
  @Override
  public void setup() {
    g=new Graphics(this,32,32);
    g.beginShape();
    fill(255,0,0);
    rect(0,0,16,16);
    fill(0,255,0);
    rect(16,0,16,16);
    fill(0,0,255);
    rect(0,16,16,16);
    g.endShape();
  }
  @Override
  public void update() {}
  @Override
  public void display() {
    tint(255,127);
    image(g.texture,mouse.ox,mouse.oy,u,u);
    noTint();
    image(g.texture,mouse.ox,mouse.oy);
  }
  @Override
  public void displayWithCam() {
    tint(255,127,127,127);
    image(g.texture,mouse.x-64,mouse.y,64,64);
    tint(127,127,255,127);
    image(g.texture,mouse.x-32,mouse.y);
    //---
    image(g.texture,0,0,64,64);
  }
  @Override
  public void frameResized() {}
  @Override
  public void dispose() {
    super.dispose();
  }
}
```

一个假的鼠标

```java
public class Screen0097 extends ScreenCore2D{
  Graphics g;
  @Override
  public void setup() {
    g=new Graphics(this,32,32);
    g.beginShape();
    fill(255,0,0);
    rect(0,16,16,16);
    fill(0,255,0);
    rect(0,0,16,16);
    fill(0,0,255);
    rect(16,0,16,16);
    g.endShape();
    Gdx.graphics.setSystemCursor(SystemCursor.None);
  }
  @Override
  public void update() {}
  @Override
  public void display() {
    int a=255,b=0;
    tint(
      mouse.left?a:b,
      mouse.center?a:b,
      mouse.right?a:b,127);
    image(g.texture,mouse.ox,mouse.oy,u,u);
  }
  @Override
  public void displayWithCam() {}
  @Override
  public void frameResized() {}
  @Override
  public void dispose() {
    super.dispose();
  }
}
```
