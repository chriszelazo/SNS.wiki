#SNS Payments 
`Swiper No Swiping`

====

## Demo
<a href="http://www.youtube.com/watch?feature=player_embedded&v=kd1O4eFoLsk
" target="_blank"><img src="http://img.youtube.com/vi/kd1O4eFoLsk/0.jpg" 
alt="Quick demo of the hackathon project." border="10" /></a>

We won grand prize for this project at [SDHacks](http://sdhacks.io) this fall. This is a supplementary blog because our [Devpost](http://devpost.com/software/sns) page is a bit sparse. Also it was so hard for us to find information on the topic that we felt we might as share everything we learned for anyone coming after us.

We built a swipeless magnetic-card payment system that doesn't rely on NFC. (Read _DIY Samsung Pay_)

## Inspiration
We love Apple Pay but around us, that limits us mostly to Walgreen's purchases. We think Coin is cool, but it still limits the number of cards one can connect and the places it can be used. We want to have all of our cards on our devices and be able to pay as many places as possible.

We also wanted to see if we could improve on some basic projects such as [these](http://www.instructables.com/id/Magnetic-stripe-card-spoofer/?ALLSTEPS) but somehow make them completely contact-less.

## What it does
Simulates the swipe of a magnetic strip card, without the use of NFC, such that it is compatible with any existing card swipe reader.

## How credit cards work

## How information is encoded on magstripes
Magstripes are made up of many little bar magnets held together in a thin plastic film. They (generally) contain 3 different "tracks". Each track holds a different amount alphanumeric information and are used for different purposes.

* Track 1 (IATA): 
"International Air Transport Association" stores more information than Track 2, and contains the cardholder's name as well as account number and other discretionary data. This track is sometimes used by the airlines when securing reservations with a credit card.

* Track 2 (ABA): 
"American Banking Association" is currently most commonly used, though credit card companies have been pushing for everyone to move to Track 1. This is the track that is read by ATMs and credit card checkers. The ABA designed the specifications of this track and all world banks must abide by it. It contains the cardholder's account, encrypted PIN, plus other discretionary data.

[Source](http://www.acmetech.com/documentation/credit_cards/magstripe_track_format.html)

_From [kjmagnetics.com](https://www.kjmagnetics.com/blog.asp?p=magnetic-stripes):_
>There are actually three tracks, or stripes of data along the magnetic strip of a credit card.  The most common standard includes:

## How SNS works
* Magnetic card stripe information is encoded into an audio file.
* Play the card audio out of the phone and through a small audio amplifier.
* Send the output of the amplifier through an induction loop (small wire coil) to create a fluctuating magnetic field.

## Why it works

# Let's build it

### 
First we add a credit/debit card into the app. Our hackathon iOS app is hard-coded to work with Visa, Mastercard, Discover, or AMEX cards (but this limitation could be easily removed as it is only to add the aesthetic of card images). 

> add_card.png

Then we encode this basic card information into a WAV file using this [clever bit of code](http://www.instructables.com/files/orig/FHO/7J4O/FJD5CHOG/FHO7J4OFJD5CHOG.zip) written by [Geohot](https://en.wikipedia.org/wiki/George_Hotz). We translated his C++ code into Objetive-C for convenience to use within the iOS app. This creates a small WAV audio file that contains the binary representation of the whatever track data you want to be "swiped".

Now using our iOS app, you can tap on the card you just created and it will play the WAV file that was generated for that particular card. What we have done is splice an 1/8" audio cable and run the L and R signals into the audio amplifier (even though this is a mono track).

Don't be naughty, this is for educational purposes only. 

# Built By
**Chet Lemon**: [GitHub](https://github.com/clemon/), [LinkedIn](https://www.linkedin.com/in/chetjlemon)

**Kesav Mulakaluri**: [GitHub](https://github.com/kesavm/), [LinkedIn](https://www.linkedin.com/in/kesav-mulakaluri-76151a66)

**Chris Zelazo**: [GitHub](https://github.com/chriszelazo/), [LinkedIn](https://www.linkedin.com/in/chriszelazo
)

Todo:
* Talk about card track information
* Talk about how we encode and decode this card info on either end
* Fix frequency things
* Remove Kesav's CC number hack
* Remove Chet's hacky Android code
* Fill in images
* Learn physics to explain this correctly
* Diagrams