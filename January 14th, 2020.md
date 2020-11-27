- davidad's notes
    - Bartosz teaching today.
    - # So, functors!
        - Haskell programmers often encounter CT first by asking "where does the name Functor come from?"
        - We'll be jumping ahead a little because some of our example functors will use recursion—recursive data types—which we won't really study until later, but you have to get some hands-on experience with some things.
        - ## Identity functor
            - We know this is important, because we talked about the category of categories, in which functors are morphisms, so it's important in order to form a category that there be identity functors.
            - ## How do we write Functors in Haskell?
            - ### The first part is a function on objects,
                - is a function on types: objects are data types.
                - So what this means is: you give me a type, and I'll give you a data type that depends on this
                - It might be nice to have a $$\Lambda$$ syntax for this, because it's really a function $$\mathsf{Type}\rightarrow\mathsf{Type}$$, but traditionally we use keywords like `data`.
                - ```data Identity a ```
                    - `a` is a variable that can be filled in for any type, ranging over the whole of `Hask`
                - ```data Identity a = MkId a```
                    - `MkId` is a **constructor**
                - Question: What am I defining here?
                    - I'm defining a new type `Identity`, and I'm also defining the data constructor `MkId`.
                    - This is a full-blown definition. We'll see more definitions like this.
                - Comment: the syntax is a little bit confusing here! Don't you think that GADT syntax would be better?
                    - ```data Identity a where
	MkId :: a -> Identity a```
                    - Maybe, but if you want to be fluent in Haskell, you should understand the standard ADT syntax
                - How do I make a value of this type?
                    - ```x :: Identity String
x = MkId "Hi!"```
                - Question: is there a body of `MkId`?
                    - Answer: no, this is really it, there's no hidden logic
                        - davidad: I'd say the compiler synthesizes the body
                - A **type constructor** like `Identity` is not a morphism in `Hask`, it maps objects to objects, but it isn't a map __from__ an object to an object – that would be a natural transformation
                    - Distinguish from the identity __function__ $$\lambda x . x$$
                - Is `Identity String` the same object in `Hask` as `String`? Let's not get into that discussion, but at least it's isomorphic.
                - Question: is it possible for a Haskell functor to map a type to another type that doesn't start with the functor's name?
                    - We could use `type Identity a = a`, and this would work up to a point, but it would break when we go to define an instance.
            - ### The second part is mapping morphisms,
                - also known as **lifting** in Haskell, or in mathematics also sometimes.
                - `mapId :: (a -> b) -> (Identity a -> Identity b)`
                    - This is a higher-order function (takes a function and returns a function)
                    - And it's highly polymorphic (takes two type parameters)
                    - Implementation:
```mapId f (MkId z) = MkId (f z)```
                    - Question: If `z` is a variable of type `a`, why don't we define `data Identity a = MkId (z : a)`?
                - The **typeclass** `Functor`
                    - ```class Functor f where
	fmap :: (a -> b) -> (f a -> f b)```
                - Implementing the typeclass:
                    - ```instance Functor Identity where
	fmap f (MkId a) = MkId (f a)```
                - Question: What's the categorical interpretation of typeclasses?
                    - Answer: we can't agree, check Twitter
                        - https://twitter.com/BartoszMilewski/status/1216519543335653376
                - Question: How does pattern matching work?
                - How does the compiler know that I'm talking about a type constructor in the typeclass declaration, rather than just a type?
                    - Because in the type signature of `fmap`, `f` is a applied to a type
                - Question: I'm trying to match to the CT picture. It's kind of funny because these are only endofunctors on $$\mathsf{Hask}$$ (although those are important), but another question is how do you know it preserves composition and identity?
                    - The answer is no, this is something that cannot be expressed in Haskell. We have to do it on the side on a piece of paper. It's __supposed__ to preserve identity and composition.
                    - Here's a semi-positive answer: yes and no. If you create your functor in the usual way, using ordinary algebraic data types (polynomial), the compiler knows exactly what you mean when you say "I want this to be a Functor".
                    - I could have said `deriving Functor` at the end of the data declaration.
                    - And in this case it will generate a lawful Functor. Why is this automatically lawful? Because if you used products, coproducts and exponentials, the compiler uses the information that's been proven.
                    - You can write unlawful Functors, and the effects of this will be that your program might do something weird, depending on the situation. It won't explode, but it's on you.
        - ### Another example, `Maybe`:
            - ```data Maybe a = Nothing | Just a
instance Functor Maybe where
  fmap g Nothing = Nothing
  fmap g (Just a) = Just (g a)```
