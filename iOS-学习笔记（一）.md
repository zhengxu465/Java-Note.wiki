##How to use vectors in Xcode 6.3:

Save an image as a .pdf file at the proper @1x size (e.g. 44x44 for a toolbar button).

In your Images.xcassets file, create a new Image Set.

In the Attributes Inspector, set the Scale Factors to Single Vector.

Drag and drop your pdf file into the All, Universal section.

You can now refer to your image by its name, just as you would any .png file.
(E.g. [UIImage imageNamed:@"myImage"])


**IB** means interface builder, tells developers this is not ordinary function.

Editor--> Size to fit content

添加图片前先把button中的text删除




