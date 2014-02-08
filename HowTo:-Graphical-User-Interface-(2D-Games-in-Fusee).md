In this HowTo we will take a look at the new GUI system in Fusee. You will learn how to write static text onto the screen, how to make custom styled buttons and how to load a background image in 10 easy steps. Fortunately, you don't need to know anything about 3D rendering because Fusee will do the complicated work for you! So let's get started and let's write a simple "spot the difference" game.

<p align="center">
<img src="https://raw.github.com/wiki/FUSEEProjectTeam/Fusee/spotthediff_screen.jpg", alt="This is what the game will look like" /> 
</p>

***

**1. Preparation**

Start a new Fusee project and call it "MySpotTheDiff". Download this [image file](https://raw.github.com/FUSEEProjectTeam/Fusee/feat_text_gui/src/Engine/Examples/SpotTheDiff/Assets/spot_the_diff.png) and this [font file](https://raw.github.com/FUSEEProjectTeam/Fusee/feat_text_gui/src/Engine/Examples/SpotTheDiff/Assets/Cabin.ttf) (right click, save as) and add them to the project's assets folder. If you don't have Fusee yet, don't know how to start a new project or don't know how to add assets, take a quick look at [[HowTo: First Steps]] and follow the first four steps. That's all you need to know right now.

***

**2. GUIHandler**

The first thing you need is a _GUIHandler_. It's just like an ordinary C# list with some special functions. Think of it as a list of different elements  you want to draw onto the screen such as buttons, sliders, rectangles, and so on (in Fusee we call them _GUIElement_s). Therefore, we have to tell the _GUIHandler_ to which _RenderContext_ he is attached to. You can have more than one _GUIHandler_ (e.g. one for the main menu GUI and one for the ingame GUI) and attach and detach them from an _RenderContext_ whenever you need to.

Add a variable, create an object of the type _GUIHandler_ in our _Init_ function and attach this _GUIHandler_ to our default _RenderContext_. Furthermore, set the screen width and screen height like this:

```C#
private GUIHandler _guiHandler;

public override void Init()
{
    Width = 616;
    Height = 688;

    // GUIHandler
    _guiHandler = new GUIHandler();
    _guiHandler.AttachToContext(RC);
```

***

**3. Loading Fonts and Creating Text**

Now we need a font file to write text onto the screen. You can use any kind of TrueType fonts (*.ttf) or even load a system font - but be careful: not everyone has the same system fonts. It's better to find free fonts on the web and place them in your project's assets folder. What we need in Fusee to reference fonts is a variable of the type _IFont_. This type carries all the information Fusee needs in order to render text onto a screen. Keep in mind that you can't change the font size after loading. But don't worry, we will show you how to use more than one font size in just a second.

In Addition, we need an object of the type _GUIText_. The constructor takes several parameters: the _String_ you want to write onto the screen, an _IFont_ variable and the coordinates where the text should be placed on the screen. Usually, the default color of text is black but in this case we want to change it to white. This can be done with the _TextColor_ property of a _GUIText_. Then, we just add this element to our _GUIHandler_.

Add these variables at the top (below your _GUIHandler_ variable):

```C#
private IFont _guiFontCabin18;
private IFont _guiFontCabin24;
private GUIText _guiText;
```

And add this in the _Init_ function (below the _GUIHandler_ code):

```C#
// font + text
_guiFontCabin18 = RC.LoadFont("Assets/Cabin.ttf", 18);
_guiFontCabin24 = RC.LoadFont("Assets/Cabin.ttf", 24);

_guiText = new GUIText("Spot all seven differences!", _guiFontCabin24, 310, 35);
_guiText.TextColor = new float4(1, 1, 1, 1);

_guiHandler.Add(_guiText);
```

**4. The Background Image**

This is easy: We create an object of the type _GUIImage_ and add it to our _GUIHandler_. You can load any kind of image and even transparent *.png files! You will notice that the constructor has some strange parameters. The first one is the file we want to load and the second, third and fourth parameter is the position. But why is there a _-5_? That's the so-called z-index. We want the background image to be in the back so that other _GUIElement_s are rendered in front of it. A lower value means it's further away. If you don't set this parameter (or give other elements the same value) then the elements will be rendered according to their order in the _GUIHandler_. The last two parameters are the size of the image.

Add this at the top:

```C#
private GUIImage _guiImage;
```

And this in our _Init_ function:

```C#
// image
_guiImage = new GUIImage("Assets/spot_the_diff.png", 0, 0, -5, 600, 650);
_guiHandler.Add(_guiImage);
```

***

**5. Setting up Buttons**

We want the user to be able to click on all the differences in the bottom image. Sounds like a good job for a _GUIButton_! We just need to make the buttons completely transparent. Then, when the user clicks on one of the buttons, we make its black border visible so that it looks like a rectangle. To shorten our code we should first declare an array of _GUIButton_s with a special constructor. This constructor only requires four parameters: left, top, width and height. We then iterate through this array and set up the color of the button (remember: transparent!), the color and width of its border and an event listener. An event listener listens for a specific user triggered event, e.g. a click on a button. We want to call a function which makes the button visible whenever a user clicks on one of the differences. The good thing is: We don't have to find out which button was clicked, because the event listener has a parameter called _sender_ which tells us which button it was. We use it to make the specific button's border visible.

Add this at the top:

```C#
private GUIButton[] _guiDiffs;
```

And this in our _Init_ function:

```C#
// buttons / rectangles
_guiDiffs = new GUIButton[7];

_guiDiffs[0] = new GUIButton(240, 328, 40, 40);
_guiDiffs[1] = new GUIButton(3, 595, 40, 40);
_guiDiffs[2] = new GUIButton(220, 580, 40, 40);
_guiDiffs[3] = new GUIButton(325, 495, 40, 40);
_guiDiffs[4] = new GUIButton(265, 435, 40, 40);
_guiDiffs[5] = new GUIButton(490, 540, 40, 40);
_guiDiffs[6] = new GUIButton(495, 605, 40, 40);

for (int i = 0; i < 7; i++)
{
    _guiDiffs[i].ButtonColor = new float4(0, 0, 0, 0);

    _guiDiffs[i].BorderColor = new float4(0, 0, 0, 1);
    _guiDiffs[i].BorderWidth = 0;

    _guiDiffs[i].OnGUIButtonDown += OnDiffButtonDown;

    _guiHandler.Add(_guiDiffs[i]);
}
```

And this below our _Init_ function:

```C#
private void OnDiffButtonDown(GUIButton sender, MouseEventArgs mea)
{
    sender.BorderWidth = 2;
}
```

***

**6. Setting up a Panel**

Another easy step, but what is a _GUIPanel_? A panel can group other _GUIElement_s together and give them a headline. This is a hierarchical structure which means that the position of the children of a _GUIPanel_ depends on the position of the _GUIPanel_ itself. You could for example add some buttons (we are going to do this here!) to such a panel and then you position the panel in the middle of the screen. In this case, you just have to set the coordinates of the panel, the buttons inside the panel will move accordingly!

Add this at the top:

```C#
private GUIPanel _guiPanel;
```

And this in our _Init_ function:

```C#
// panel
_guiPanel = new GUIPanel("Menu", _guiFontCabin18, 10, 10, 150, 110);
_guiHandler.Add(_guiPanel);
```

***

**7. Two more Buttons**

We are almost done! We just need two more buttons so that the user can reset the game or make all buttons visible. This step is similar to the fifth step but this time we want to have text on the buttons. Furthermore, we need three more event listeners: _OnGUIButtonUp_ (which fires when the user stops clicking on a button), _OnGUIButtonEnter_ and _OnGUIButtonLeave_ (they fire when the cursor is on a button or leaves again, think of a _hover effect_). We can use them to enhance the user experience in this menu. Then, we add them as children of our _GUIPanel_.

Add this at the top:

```C#
private GUIButton _guiResetButton;
private GUIButton _guiSolveButton;
```

And this in our _Init_ function:

```C#
// reset button
_guiResetButton = new GUIButton("Reset", _guiFontCabin18, 25, 40, 100, 25);

_guiResetButton.OnGUIButtonDown += OnMenuButtonDown;
_guiResetButton.OnGUIButtonUp += OnMenuButtonUp;
_guiResetButton.OnGUIButtonEnter += OnMenuButtonEnter;
_guiResetButton.OnGUIButtonLeave += OnMenuButtonLeave;

_guiPanel.ChildElements.Add(_guiResetButton);

// solve button
_guiSolveButton = new GUIButton("Solve", _guiFontCabin18, 25, 70, 100, 25);

_guiSolveButton.OnGUIButtonDown += OnMenuButtonDown;
_guiSolveButton.OnGUIButtonUp += OnMenuButtonUp;
_guiSolveButton.OnGUIButtonEnter += OnMenuButtonEnter;
_guiSolveButton.OnGUIButtonLeave += OnMenuButtonLeave;

_guiPanel.ChildElements.Add(_guiSolveButton);
```

And this below our _OnDiffButtonDown_ function:

```C#
private void OnMenuButtonDown(GUIButton sender, MouseEventArgs mea)
{
    sender.BorderWidth = 2;
}

private void OnMenuButtonUp(GUIButton sender, MouseEventArgs mea)
{
    sender.BorderWidth = 1;

    // make them visible or hide them?
    var bWidth = (sender == _guiSolveButton) ? 2 : 0;

    foreach (var guiButton in _guiDiffs)
        guiButton.BorderWidth = bWidth;
}

private static void OnMenuButtonEnter(GUIButton sender, MouseEventArgs mea)
{
    // if left mouse button is pressed
    if (Input.Instance.IsButton(MouseButtons.Left))
        sender.BorderWidth = 2;

    sender.TextColor = new float4(0.8f, 0.1f, 0.1f, 1);
}

private static void OnMenuButtonLeave(GUIButton sender, MouseEventArgs mea)
{
    sender.BorderWidth = 1;
    sender.TextColor = new float4(0f, 0f, 0f, 1);
}
```

***

**8. Render!**

We have everything we need! We just need to add one more line to the _RenderAFrame_ function to tell our _GUIHandler_ to render the GUI. That's it! Run the game and start playing!

Replace the _RenderAFrame_ function by this or just add the new line:

```C#
public override void RenderAFrame()
{
    RC.Clear(ClearFlags.Color | ClearFlags.Depth);
    _guiHandler.RenderGUI();
    Present();
}
```

***

**9. Resizing**

One more thing: You will notice a strange behaviour if you resize the window. All the elements will be stretched and look weird. There is an easy solution: call the _Refesh_ function of your _GUIHandler_ whenever the window gets resized. This will recalculate the elements size and position.

Add this at the end of your _Resize_ function:

```C#
    // refresh all elements
    _guiHandler.Refresh();
```

***

**10. Next Steps**

Well done! You've just finished your first 2D game written in FUSEE. Take a look at [[HowTo: Fusee on Web]] to find out how you can export your game to HTML so that you can run it in a browser and share it with your friends.

If you want to add new features, here are some ideas:

- Add a counter which shows how many differences are left (you can change the _Text_ property of a GUIText element)!
- Right now, the player can only click on the bottom picture to mark the differences. Wouldn't it be better if he could click on both pictures? The button on the other picture should then be made visible, too. Look at the _Tag_ property of a GUIElement for this purpose. It can store almost every kind of information. 
- Add more levels and let the user select which one he wants to play.

Have fun!

***

**Appendix: Complete Code**

```C#
using Fusee.Engine;
using Fusee.Math;

namespace Examples.MySpotTheDiff
{
    public class MySpotTheDiff : RenderCanvas
    {
        private GUIHandler _guiHandler;

        private IFont _guiFontCabin18;
        private IFont _guiFontCabin24;
        private GUIText _guiText;

        private GUIImage _guiImage;

        private GUIButton[] _guiDiffs;

        private GUIPanel _guiPanel;

        private GUIButton _guiResetButton;
        private GUIButton _guiSolveButton;

        public override void Init()
        {
            Width = 616;
            Height = 688;

            // GUIHandler
            _guiHandler = new GUIHandler();
            _guiHandler.AttachToContext(RC);

            // font + text
            _guiFontCabin18 = RC.LoadFont("Assets/Cabin.ttf", 18);
            _guiFontCabin24 = RC.LoadFont("Assets/Cabin.ttf", 24);

            _guiText = new GUIText("Spot all seven differences!", _guiFontCabin24, 310, 35);
            _guiText.TextColor = new float4(1, 1, 1, 1);

            _guiHandler.Add(_guiText);

            // image
            _guiImage = new GUIImage("Assets/spot_the_diff.png", 0, 0, -5, 600, 650);
            _guiHandler.Add(_guiImage);

            // buttons / rectangles
            _guiDiffs = new GUIButton[7];

            _guiDiffs[0] = new GUIButton(240, 328, 40, 40);
            _guiDiffs[1] = new GUIButton(3, 595, 40, 40);
            _guiDiffs[2] = new GUIButton(220, 580, 40, 40);
            _guiDiffs[3] = new GUIButton(325, 495, 40, 40);
            _guiDiffs[4] = new GUIButton(265, 435, 40, 40);
            _guiDiffs[5] = new GUIButton(490, 540, 40, 40);
            _guiDiffs[6] = new GUIButton(495, 605, 40, 40);

            for (int i = 0; i < 7; i++)
            {
                _guiDiffs[i].ButtonColor = new float4(0, 0, 0, 0);

                _guiDiffs[i].BorderColor = new float4(0, 0, 0, 1);
                _guiDiffs[i].BorderWidth = 0;

                _guiDiffs[i].OnGUIButtonDown += OnDiffButtonDown;

                _guiHandler.Add(_guiDiffs[i]);
            }

            // panel
            _guiPanel = new GUIPanel("Menu", _guiFontCabin18, 10, 10, 150, 110);
            _guiHandler.Add(_guiPanel);

            // reset button
            _guiResetButton = new GUIButton("Reset", _guiFontCabin18, 25, 40, 100, 25);

            _guiResetButton.OnGUIButtonDown += OnMenuButtonDown;
            _guiResetButton.OnGUIButtonUp += OnMenuButtonUp;
            _guiResetButton.OnGUIButtonEnter += OnMenuButtonEnter;
            _guiResetButton.OnGUIButtonLeave += OnMenuButtonLeave;

            _guiPanel.ChildElements.Add(_guiResetButton);

            // solve button
            _guiSolveButton = new GUIButton("Solve", _guiFontCabin18, 25, 70, 100, 25);

            _guiSolveButton.OnGUIButtonDown += OnMenuButtonDown;
            _guiSolveButton.OnGUIButtonUp += OnMenuButtonUp;
            _guiSolveButton.OnGUIButtonEnter += OnMenuButtonEnter;
            _guiSolveButton.OnGUIButtonLeave += OnMenuButtonLeave;

            _guiPanel.ChildElements.Add(_guiSolveButton);
        }

        private void OnDiffButtonDown(GUIButton sender, MouseEventArgs mea)
        {
            sender.BorderWidth = 2;
        }

        private void OnMenuButtonDown(GUIButton sender, MouseEventArgs mea)
        {
            sender.BorderWidth = 2;
        }

        private void OnMenuButtonUp(GUIButton sender, MouseEventArgs mea)
        {
            sender.BorderWidth = 1;

            // make them visible or hide them?
            var bWidth = (sender == _guiSolveButton) ? 2 : 0;

            foreach (var guiButton in _guiDiffs)
                guiButton.BorderWidth = bWidth;
        }

        private static void OnMenuButtonEnter(GUIButton sender, MouseEventArgs mea)
        {
            // if left mouse button is pressed
            if (Input.Instance.IsButton(MouseButtons.Left))
                sender.BorderWidth = 2;

            sender.TextColor = new float4(0.8f, 0.1f, 0.1f, 1);
        }

        private static void OnMenuButtonLeave(GUIButton sender, MouseEventArgs mea)
        {
            sender.BorderWidth = 1;
            sender.TextColor = new float4(0f, 0f, 0f, 1);
        }

        public override void RenderAFrame()
        {
            RC.Clear(ClearFlags.Color | ClearFlags.Depth);
            _guiHandler.RenderGUI();
            Present();
        }

        public override void Resize()
        {
            RC.Viewport(0, 0, Width, Height);

            var aspectRatio = Width/(float) Height;
            RC.Projection = float4x4.CreatePerspectiveFieldOfView(MathHelper.PiOver4, aspectRatio, 1, 10000);

            // refresh all elements
            _guiHandler.Refresh();
        }

        public static void Main()
        {
            var app = new MySpotTheDiff();
            app.Run();
        }
    }
}