# HOLESALE · Open designs

These designs let you check dimensions without publishing a listing or placing an order. The examples are layout calculations. Verify your stock, material, clearances and cutting process with the workshop.

## Planter rack

In the [marketplace](https://10234567z.github.io/holesale-live/), choose **Sell → Open planter rack → Select all (6)** to inspect the [birch plywood top plate](https://10234567z.github.io/holesale-live/planter-rack.svg). The 384 × 264 mm plate has six square openings, each 96 × 96 mm. With 3 mm clearance on each edge, a Ø95 mm disk needs 101 mm. A Ø90 mm disk needs exactly 96 mm. For a batch of six with Ø95 mm preferred and Ø90 mm permitted, the minimum fits once per opening.

## Four-print mount and Solar System labels

The [four-print mount](https://10234567z.github.io/holesale-live/four-print-mount.svg) holds four 6 × 4 inch prints in a 16 × 12 inch frame. Its 146.4 × 95.6 mm windows leave 3 mm overlap per edge, following [framing guidance](https://picturegalleryuk.com/how-to-measure-your-artwork-for-a-picture-mount). The label dimensions follow [published trim sizes](https://fprint.co.uk/artwork-guidelines/).

1. Open the mount SVG in [Workshop](https://10234567z.github.io/holesale-live/workshop/). Choose **Exchanges → Public label design → Solar System labels**. The [specification](planet-labels.json) links one label per planet to NASA Science. These are independent references; no affiliation is implied.
2. Set clearance to 5 mm. Two rotated 85 × 55 mm rectangles fit each window. At 6 mm, the 85 mm edge needs 97 mm across the short side, leaving room for only one preferred rectangle per window in the other orientation. The permitted 55 mm squares fit all eight.
3. Review the destinations and select **Include QR artwork** for the complete set. Use light, printable stock. **Export review SVG** includes the full flattened job and artwork. Keep it private. Dimensions refer to the trim line; the export adds no bleed or machine commands.

## Publish your own label set

Copy [planet-labels.json](planet-labels.json) and keep the `holesale/labels/v1` format.

- Use a title of up to 64 characters. Set `width`, `height`, `minWidth` and `minHeight` in millimetres, each between 55 and 1,000. Minimum dimensions cannot exceed preferred dimensions. The 55 mm minimum allows room for the QR quiet zone and title.
- Supply 1–40 labels. Each needs a name of 1–16 letters, digits, spaces or hyphens and a public HTTPS destination of at most 120 characters, without a fragment. The list sets the quantity.
- Host the UTF-8 JSON file (up to 16 KB) at a public HTTPS URL with `Access-Control-Allow-Origin: *`, no redirects or authentication. In Workshop, choose **Exchanges → Public label design → Open another publisher** and enter the URL.

The original planter rack SVG, mount and label specification are dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). This dedication excludes linked resources. For the accompanying buyer network, see [NOTICE](https://github.com/10234567Z/holesale-buy/blob/main/NOTICE.txt) and [LICENSE](https://github.com/10234567Z/holesale-buy/blob/main/LICENSE.txt).
