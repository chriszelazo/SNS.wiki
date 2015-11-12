# SNS Payments
> Swiper No Swiping
---

# Demo
<a href="http://www.youtube.com/watch?feature=player_embedded&v=kd1O4eFoLsk
" target="_blank"><img src="http://img.youtube.com/vi/kd1O4eFoLsk/0.jpg" 
alt="Quick demo of the hackathon project." border="10" /></a>

We are Chet, Kesav and Chris.

We won grand prize for this project at [SDHacks](http://sdhacks.io) this fall. This is a supplementary blog because our [Devpost](http://devpost.com/software/sns) page is a bit sparse.

We built a swipeless magnetic-card payment system that doesn't rely on NFC. (Read _DIY Samsung Pay_)

# Inspiration
We love Apple Pay but around us, that limits us mostly to Walgreen's purchases. We want to have all of our cards on our devices and be able to pay anywhere we go.

We also wanted to see if we could improve on some basic projects such as [these](http://www.instructables.com/id/Magnetic-stripe-card-spoofer/?ALLSTEPS).

# What it does
Simulates the swipe of a magnetic stip card, without the use of NFC, such that it is compatible with any existing card swipe reader.

# How it works
First we add a credit/debit card into the app. (Our hackathon iOS app is hard-coded to work with Visa, Mastercard, Discover, or AMEX cards).

> add_card.png

Then we encode this basic card information into a WAV file using this [clever bit of code](http://www.instructables.com/files/orig/FHO/7J4O/FJD5CHOG/FHO7J4OFJD5CHOG.zip) written by [Geohot](https://en.wikipedia.org/wiki/George_Hotz). We translated his C++ code into Objetive-C for convenience to use within the iOS app. This creates a small WAV audio file that contains the binary representation of the whatever track data you want to be "swiped".

Now using our iOS app, you can tap on the card you just created and it will play the WAV file that was generated for that particular card. What we have done is splice an 1/8" audio cable and run the L and R signals into the audio amplifier (even though this is a mono track).

Don't be naughty, this is for educational purposes only. 

Todo:
* Fix frequency things
* Remove Kesav's CC number hack
* Remove Chet's hacky Android code
* Fill in images
* Learn physics to explain this correctly
* Diagrams