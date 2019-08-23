## Discussion

I have chosen to do my planning and programming internal on the game, **Vape Nation**. Vape nation will be a game which consists of a Juul being the character. There will be obstacles and power-ups which will be moving toward the Juul. You will need to avoid the obstacles, as this will cause cracks (lives) to affect the Juul pods life. Once the Juul has taken damage 3 times (3 lives) the game will be over. You will need to gather the power-ups in order to keep the game going. These power-ups will be additional Juul pods which will refill the juice. The juice automatically reduces as the game is being played will be working on a timer, in order to ensure that the game continues the player will have to get at least 1 Juul pod every 30 seconds. 

## Wire-frame

I am going to make a wire-frame which will provide a basic idea of the game's interface and what each part will do. It will consist of polygons which will be in place of things such as much game panel, characters, obstacles, labels and text boxes which will display the score, lives, and time 
![game interface wireframe](https://github.com/zackgymboy/Assessment/blob/master/assessment.png1)

## Game

I will have 3 characters which will have their own distinct classes. 
The first one will be my character which I have control of, this will be the Juul pen and I will have control of this character using the 4 arrow keys, left, right, up and down. This character will move around on a timer called tmrJuul this means for every tick of key-down my character will move around on the selected keys axis and will visualize it as being animated. 

This first bit of code here is what the character is constantly reading in order to move around the screen whilst keys are down, it is in the juul.cs class tab.
``  
public void moveJuul(string move)
        {
            juulRec.Location = new Point(x, y);

            if (move == "right")
            {
                if (juulRec.Location.X > 540) // is spaceship within 50 of right side
                {

                    x = 10;
                    juulRec.Location = new Point(x, y);
                }
                else
                {
                    x += 5;
                    juulRec.Location = new Point(x, y);
                }

            }
            if (move == "left")
            {
                if (juulRec.Location.X < 10) // is spaceship within 10 of left side
                {

                    x = 10;
                    juulRec.Location = new Point(x, y);
                }
                else
                {
                    x -= 5;
                    juulRec.Location = new Point(x, y);
                }

            }
            if (move == "up")
            {
                if (juulRec.Location.Y < 10) // is spaceship within 10 of left side
                {

                    y = 10;
                    juulRec.Location = new Point(x, y);
                }
                else
                {
                    y -= 5;
                    juulRec.Location = new Point(x, y);
                }

            }
            if (move == "down")
            {
                if (juulRec.Location.Y < 10) // is spaceship within 10 of left side
                {

                    y = 10;
                    juulRec.Location = new Point(x, y);
                }
                else
                {
                    y += 5;
                    juulRec.Location = new Point(x, y);
                }

This next part of code is the tmrJuul code which is found in the frmVape tab
``
 private void FrmVape_KeyDown(object sender, KeyEventArgs e)
        {
            if (e.KeyData == Keys.Left) { left = true; }
            if (e.KeyData == Keys.Right) { right = true; }
            if (e.KeyData == Keys.Up) { up = true; }
            if (e.KeyData == Keys.Down) { down = true; }
        }
        private void FrmVape_KeyUp(object sender, KeyEventArgs e)
        {
            if (e.KeyData == Keys.Left) { left = false; }
            if (e.KeyData == Keys.Right) { right = false; }
            if (e.KeyData == Keys.Up) { up = false; }
            if (e.KeyData == Keys.Down) { down = false; }
        }

The other 2 characters will be my obstacles. 1 of them will be a teacher which I have made myself in pixelart.com. This will run on a timer call




