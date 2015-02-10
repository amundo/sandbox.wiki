also see: sandbox/viewsAndModels
a very incomplete tutorial heading in the same direction as this discussion but at a much higher level
come to think of it maybe this content could be turned into the end of that tutorial

I need to write it with API in mind basically, right?

well. we have lots of decisions to face on the app

And generalize the functions?


basically we're already at the non-trivial stage

even our little demo has all hte problems of a real app

updating, syncing between the data layer (models) & the UI (views), etc

we need data events or else our functions will become hopelessly coupled

Oh interesting

So what might a data event look like? What's its essential purpose?

well so


you edit the trnascription field right

Right

it tokenizes

Right

then you add a word at the end (say)

it retokenizes at some point

Right

now we have a new word {}

Yay!

so, the .words thing needs to rerender

Right

AND the words [] thing needs to be updated

Yup

so there are two kinds of things: the view objects and the data objects

and there needs to be some sort of communication between those objects

there are lots and lots of ways to do this

the thing that's annoying is that js has an event system which works fine, but it can only be "dispatched" on dom objects

but sometimes you want it to be "dispatched" on data objects

(arrays or whatever)

so there are little libraries that do this sort of thing

backbone has one, there are tons

but the upshot is, you say stuff like

Ah right

wordsView.listenTo(phrase.words, this.render)

er, no wait

like:

sorry that was backwards, it would go:

view.listenTo(app.words, 'add', this.render);

for instance

so you'd define a data event called add on the words array which does two things: 1) pushes on the new word, and 2) announces "hey, i added a word!"

just like a button can say "hey, click me"

so if you think of our little demo

we have 4 different views of that phrase data

the JSON view

and 3 templated vies

views

it's the same thing

Got it. Yeah our demo is already doing this in a naive way

right, it's doing it through coupled functions

but this is why, for instance, wecan't easily hook up the select change to update the JSON

Ah but those functions need to be able to run in various orders

yeah. so the event-driven business is what they call "inversion of control"

http://addyosmani.github.io/backbone-fundamentals/#events

i'm loathe to include backbone since it's a bit weird

to a noob

but really we need the stuff it has

i think we might be able to builda mix & match version of other very small libraries

Is it one of those things we can recreate ourselves?

well, we could use things like:

https://gist.github.com/badsyntax/4663217

which is just backbone's event system ripped out

i dunno.

we have to think about it .

there's no way to shield ourselves from the complexity really

Yeah

also , there's an additional challenge:

our fundame ntal data type, the Phrase, is nested

So okay basic takeaway in the meantime, so I don't slip into a state of coding paralysis:

which causes lots of difficulties

Avoid coupled functions

And define separate data events

And over time we'll work out a larger framework for how we'll handle data events

we also need to start defining view objects

so we need not just Phrase but PhraseView

I dunno, the nesting thing didn't give me much problems in my prototype

which will be responsible for a single DOM tree and its descendants

and all DOM events underneath it

Actually that's blatantly false. But I did solve those problems

well like

ok so picture this:

you have <div .phrase> (being lazy)

and under that <ul .words> with say 3 <li>'s

me llamo wugbot

and like


the user edits llamo to be glossed call-1.SG.PRES

now, we have to 1) update the appropriate word {} under phrase.words []

2) rerender

this is that business where ids become relevant

that backbone book is pretty good but not great

i mean, you could get an idea of what a real framework does from it

So four things for each level of the hierarchy, where X = text, phrase, word, or morpheme: updateX(), updateXView(), HTML <li class=X>, and a JSON object { X }

So updateX() and updateXView() are the data events?

not exactly

Well crap

the data event means like

it's like a DOM event

Oh oh right

but it's on a data object

and you "subscribe" functions to it

So in addition to those four you'll need data events that trigger the functions

the beauty of it is

that you can subscribe whatever you want to to that event

Got it. Putting it on the data object was a good way for me to understand that

and the data object itself doesn't care

Yeah that's a beautiful schema

it just sort of announces in the sky

"hey i did this thing"

and the things are views

Ok so in addition to those four things, we need two kinds of "listeners", one on changes to the JSON object and one on the changes to the DOM object, and these listeners probably return an object with data in it, that any function can do what it wants with

And this is where your .listenTo() method comes in

X.listenTo() and XView.listenTo()

views .listenTo models

what you're calling JSON is the data objects or models

Hmm I'm a little terminologically mixed up but I think I'm still on the same page with you

It goes both ways right? Views listen to models and models listen to views?

nope

models know nothing about views

Fail

they just have data methods that the views can call

so like

say, a wordEditor view is a form with some inputs say, and you submit that

yup

views can have references to "their" model

so like, you might have a wordEditor.model is a direct reference to a word

then you can say

set something on wordEditor.model

but when the word changes, the model itself is gonna fire a "hey, i changed word #12!"

and some other view might be watching that

imagine, say, a "recently changed words" sidebar or something

Ok so this is functionally equivalent to what I was doing by giving a <word id=word1>, which referenced its model

But obviously much nicer

ideally you never put crucial data into the dom

rather, a view has a model

Right, I can see the sense in that

and then the dom events do what they need to do but the view knows what its model is

Ok so I'm still just a tad unclear on one point: if there's no crucial info in the dom, how does the model know to change word #12?

because when you instantiate the view, you pass it a model

so like,

var WordView = function(el, model){

this.model = model;

this.node = el;

}

Just bc the model knows that, for example, the third <li> is always the gloss?

then

var el = // get a node from a template or something

var word = new Word({ .... })

wv = new WordView(el, word)

no you can say

*now

word.el.addEventListener('click', function(ev){



// find the delegated click target

this.model.token = this. ... .input.value

}

if you see waht i mean

So the 'this' in that last function refers to el?

no, it refers to the view

which is an object, which has a dom node as a property

cray right?

WHOA

So, poor analogy here, that's basically a live link between the JSON object and the DOM object

None of this crap with retrieving ids or properties from the DOM, then using that to find the index of the JSON object in an array

Instead the JSON object can reference the DOM mode directly

Or, other way around

Close but not quite

We need to go thru this stuff in person

Yes I should stop pestering you via an inefficient medium for this

Hehe

But basically it's the same kinda thing as when I do document.getElementById. That DOM nose gets a JS object

Or better, it's more like a template. I assign the DOM node to a JS variable before I even stick it into the tree, so obviously I can continue to work with that DOM node

I was getting my types and tokens confused (or rather, my prototypes and objects)

Man that's really elegant

Yeah far smarter people than I figured out this whole kind of thing

This was key to my understanding: "no, it refers to the view, which is an object, which has a dom node as a property"

Right

We haven't done that as yet in our app

I tried to explain things directly in terms of terms of Dom nodes directly.

Gotcha

So for our demo, since we aren't using quite the same prototypes

We may not need all this

But for EVERYTHING else we will

We can kind of fudge it for the demo

btw this is the beauteousest thing about backbone: http://backbonejs.org/#Events-catalog

Catalog of Events Here's the complete list of built-in Backbone events, with arguments. You're... -

backbonejs.org

Yup, that's pretty freakin sweet that is

Reading the intro, it seems backbone is designed for exactly our kind of careful data manipulation

Very tempting

yeah. my dayzero app was based on backbon e

Incidentally, nice example of API documentation too

but some of the stuff we don't need i guess

yeah backbone is on fleek.

Well with any library there will be things we won't need

so some thoughts:

we talked about recreating the functionality of libraries we want to use, rather than just using them directly

so in a way that amounts to using the *thinking* that has been put into a library rather than the code itself

we use their method of solving the problem, so to speak

BUT

when you have something that's as central to the code as backbone, all you accomplish by doing that is to rewrite backbone in a way that nobody else understands

unless you're careful to name your functions in the same way, or copy certain chunks of code from backbone verbatim

in other words, if somebody who knows backbone wanted to work with our code, they couldn't, not without learning our little specific instantiation of backbone

yeah

so that argues for just using backbone

i mean, there will still be challenges even with backbone

one thing about backbone that ifind kind of annoying is that they try to be backwards compatible

ugh

unlike d3, whcih just bites the bullet

so like, it depends on jquery

and

another library ccalled underscore

i saw that

so backbone requires underscore?

which is fairly nice but also implements a lot of stuff that is now basic to arrays

yeah

it requires both

yeah, irritating

i think you can use a more lightweight dom library than jquery

i dunno.

i go back and forth on this kind of thing.

so here's a thought

but at least now i have people to talk about it with

what if we did the thing where we used backbone's solutions to problems, but made our own version, BUT we used the same function names as backbone, and gave them the same behaviors

well sounds like a fork of backbone

huh

yeah sure

i mean, i'll be honest i don't undrestand all the black magic in backbone

i sppose thats exactly what it would be

well consider our convo earlier

you explained to me the concepts of model/view etc.

and now i could go code the js to do those things

hehe

so rather than taking the entirety of backbone

we just write a handful of backbone-esque functions

we probably don't need an events list, as sweet as that is

sry that was worded weird

dont need everything in the events list, as sweet as they are

no yeah like

right

some of that stuff, for instance, is for networking

and backbone has a persistence layer, and we're not really there yet

it's easy to get overwhlemed by all the complexity

and that's part of why i've been trying to stay awaay from libraries/frameowrks



i'm gonna make a tiny tiny test app

k


https://github.com/digitallinguistics/sandbox/tree/master/fern

so working there

i don't know why i called it that.


so this is a minimal test case

we want to maintain a list of words (we'll keep it a simple array of strings)

and we want two views:

1. a wordlist

2. a "status" view that just renders the number of words

pointless but makes the point

So therefore not pointless. Contradiction. QED.

hehe

ok so now i will add two "views"

that don't do anything yet

and both the word list and the word count are rendering

but that's because i'm calling their render methods on the get go

so there's a fair amount goin gon here

we can walk through it if you want


actually most all of this makes perfect sense to me

can you explain what would happen if you didnt use .bind(this)?

ok so there's this weird thing about this

the problem is gonna be deixis isnt it lol

yup deixix

if you pass a function with 'this' in it, its reference changes?

if you have an object with a method (a function which is assigned to a property of the object)

so like

var word = {

token : 'abc',

phonemes: function(){

return this.token.split('')

}

}

er, am i right heh

yeah.

then

word.phonemes() returns ['a','b','c']

since phonemes() is being *called* as a property of word, then this is set to word

cray.

BUT

if you do this:

p = word.phonemes

function word.phonemes()

p()

TypeError: this.token is undefined

the moral of the story is:

THIS IS SET BY HOW A FUNCTION IS CALLED, NOT BY HOW IT'S DEFINED


wow, that's incredibly irritating

actually it turns out ot be incredibly useful too

once you get used to it

because it's nice to be able to make this point at something else

so .bind fixes 'this' to a specific function

tho it seems crazy at first

yeah

well that's cool that .bind() exists at least

.bind says "and don't change your `this`, function! ever!"

so all of that business is why `this` is called the "context"

lol

it really is like deixis.

how interesting

jespersen would be thrilled -- this is a "shifter" par excellence

ok so one other quirk in the code I want to understand

so did you see the wordlist rendering and the word count updating?

I would expect .WordsView to be just a function that fills out a template or something, and assigns the cloned template to a variable

and then have a second function which takes the floating DOM node and inserts it in the proper place in the DOM

so like

yeah. the render() function would be where you'd handle the templating

displayWord(wordView, document.querySelector('wordsWrapper'))

maybe I just mean that render() needs to take an argument for where you want the thing to be rendered in the DOM

bc we'll be displaying words in all sorts of places

yeah. you could do it either way

there are different patterns

one thing you can do is to have a view's render method return a DOM node

and then have some other wrapper view call that render, get the returned node, and append that to its own tree

that's common with a collection view

so you could have your WordsView iterate through its collection (the Words collection) and then render a *different* view, WordView

now that word view will not talk to the dom at all, it will just make a dom node, and return it to WordsView

then WordsView puts it on its own el

er, element. whatever.

cool, that makes sense

actually backbone implements nothing in that department

this is all super helpful to see, btw

jusut to see this implemented

you *have* to write your own rendering implementation

now I have a good sense of how it'll work in our app

oh intersting

yeah but , this is still the setup

(worth a look: http://backbonejs.org/docs/backbone.html#section-143 )

so like, now we have our initialization in fern

but the next step is

1) to have a view to wrap the editor

2) have that editor append to the Words collection

3) figure out how to make the Wordlist and Wordcount views update
