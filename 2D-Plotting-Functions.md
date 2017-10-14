OctoPlot provides some 2D plotting functions that can be used to display continuous functions on a simple chart. The two functions provided are `plot` and `plotN` and are based on the GNU Octave function `plot`.

## Simple 2D plotting with `plot` ##

The most basic function is `plot`, this takes three parameters: the X and Y values to plot and a customizable `Option` parameter.

```haskell
import Graphics.Rendering.OctoPlot

x = linspace 0.0 10.0 1.0 :: Linspace Float
y = cos <$> x

main = plot x y mkDefaultOption
```

It type is:

```haskell
plot :: (Plotable a) => Linspace a -> Linspace a -> Option -> IO ()
```

You can use the `Option` returned by `mkDefaultOption` to customize the plot (see the `Option` type documentation and the [Getting Started][gs] guide).

## Multiplotting with `plotN` ##

You can also plot multiples functions at the same time using the `plotN` function:

```haskell
-- plotN :: (Plotable a)
--       => [(Linspace a, Linspace a, Option)]
--       -> Option
--       -> IO ()

import Graphics.Rendering.OctoPlot

-- The x axis for the two plots:
x = linspace (-2 * pi) 100.0 0.0 :: Linspace Float
x' = linspace 0.0 100.0 (2 * pi) :: Linspace Float

y = sin <$> x
y' = cos <$> x'

-- It's needed to customize the plot color:
xopt = mkDefaultOption { penColorOption = Blue }
x'opt = mkDefaultOption { penColorOption = Magenta }

-- Let's plot!
main = plotN [(x, y, xopt), (x', y', x'opt)] mkDefaultOption
```

OctoPlot also supports scatter plots (scattering) which can be used with the `scatter` and `scatterN` functions.

[gs]: https://github.com/alinarezrangel/hs-octoplot/blob/master/docs/getting-started.md
