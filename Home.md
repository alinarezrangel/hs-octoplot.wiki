Welcome to the hs-octoplot wiki!

OctoPlot (package `hs-octoplot`) is a very simple and easy to use plotting library for Haskell. The main idea was to make an extremely simple plotting library for simple testing. This library also includes some simulation utilities
by using the `simulate` function.

## Installing ##

You can install OctoPlot using these commands:

```sh
git clone git://github.com/alinarezrangel/hs-octoplot.git
cd hs-octoplot
cabal configure
cabal build
cabal install
```

Now you can use OctoPlot!

```haskell
import Graphics.Rendering.OctoPlot

x = linspace (-2 * pi) 200.0 (2 * pi) :: Linspace Float
y = sin <$> x

main = plot x y mkDefaultOption
```
