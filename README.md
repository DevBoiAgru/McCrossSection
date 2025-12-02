# McCrossSection

A simple tool to generate a cross section of a minecraft world, while allowing you to edit it.

Example:
![Minecraft world](assets/screenshots/example1.png)

## Features

*   Generate a random Minecraft-y cross section with a specified width and height.
*   Option to generate a world with a flat top layer.
*   Edit the generated world by painting blocks (Left click hold and drag).
*   An easily extensible block palette.
*   Save your creation as a PNG image.

## Usage

1.  **Set cross section dimensions and tile size:** Enter the desired nuumber of blocks for the width and height, along with how big 1 block is for your cross section in the input fields.
2.  **Flat top (optional):** Check the "Flat top" box if you want a flat top layer.
3.  **Generate:** Click the "Generate" button to create (or regenerate) the world.
4.  **Edit:**
    *   Select a block from the "Block Palette".
    *   Click on the canvas to replace a block with the selected one, or hold left click and drag to paint that block.
5.  **Save:** Right-click on the canvas and select "Save image as" to save your image as a PNG file.

## Replacing textures
Simply replace the block textures in `assets/` directory with whatever texture you want, from any texture pack you like.

Default textures are from texture pack [Trailer Vision](https://modrinth.com/resourcepack/trailers-vision).


## Contributing

Contributions are welcome! If you have any ideas, suggestions, or bug reports, please open an issue on the GitHub repository.

Please note though, I threw this up together quickly in 1 evening, the code quality is awful, and you! yes YOU! can help to improve it. 

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.