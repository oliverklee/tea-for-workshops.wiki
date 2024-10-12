# Exercises

## Rate your teas!

1. Add an `int` field `rating` to the `Tea` model. The field should allow the values 0-5. It should be editable in the TCA and be readable via the `TeaRepositoy`.
2. Add `TeaRepository.findTopTeas` that returns all teas that have a rating of at least 1, sorted from top rating downwards, and within the same rating in alphabetical order.
3. Create a new content element "Top teas" that lists the top teas and links to the single view.
4. Make the rating editable in the FE editor.