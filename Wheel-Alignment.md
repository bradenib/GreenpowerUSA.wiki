Look at the [wheel alignment](https://docs.plm.automation.siemens.com/data_services/resources/academic/1/se_academic/training/en_US/xid1317523/index.html?goto=xid1317603.html) from Siemens.  NOTE: You don't need SolidEdge to learn the stuff.  Follow the links, then go through the pages within the window that pops up.  It was created as a way to help learn Siemens' CAD software, SolidEdge.

The first linked activity is "Formula F24 steering assembly relationships", which might be important if you don't know the names of the relevant parts and how they go together.  Some of the important parts are inside the car and you can't see them.  Most of the important information is at the top of the pages, the rest being CAD instructions.

Next is the very important "Basic elements of the F24 steering geometry". Definitely follow this one.  What is caster, camber, toe, Ackerman?  How much of each of these does our car have?  Are they the same for both front wheels?  Should they be the same?  What values should be used for the 4 variables? 

I don't think the other links are too important.

As the links make clear, 
* there should be some castor to help the cart to track straight, but too much and it is very hard to turn
* there would be some negative camber (top of wheels in) to help with cornering, although if there are no turns, you wouldn't want any
* there should be some toe-in for better steering, but not much or it will slow down the car and wear out the tires
* there should be no Ackerman  

**Starting from Scratch**

Go to the [instruction manual](https://docs.plm.automation.siemens.com/tdoc/se-greenpwr/1.0/greenpower#uid:index_assembly:xid1104603:f24steerlnkg).  At the bottom of the page on adding the steering linkage, it tells you how to how to start.  Sometimes things are so messed up, it's easier to start from scratch.

**Testing Alignment**

Does it drive straight?  That's only one issue, of course.  If both wheels have the same massive toe-in, both wheels will pull equally and it will drive straight, but there will be a bunch of friction what will both wear down the rubber fast, but also cause a lot of rolling resistance.

Is it too hard to steer?  It could be very exhausting for the drivers if it's a 90-minute race with a lot of sharp turns.

How can we check rolling resistance?  Top speed would work, but is hard to check.  How about seeing how far the car rolls after being pushed?  The problem here is always getting the same push.  Alternatively, measure the acceleration (deceleration) with video analysis (Tracker Motion Analysis software) or using the Vernier Labquest with the ultrasonic sensor.

Results 2019
Excellent!  [See the PDF.](https://github.com/bradenib/GreenpowerUSA/blob/master/Alignment%20results.pdf).
  