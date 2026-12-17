# Case 02 · Hotel room inspection — amenities, placement and bedding

[All cases](../README.md) · [中文版](../../cases/02-hotel-inspection.md) · [View photos with detection boxes](https://infiniteera-ai.github.io/Fold-X/en/cases/02-hotel-inspection.html)

**8 photos for amenity checks · 1 separate video for bedding inspection**

Brand labels have been masked. The findings and box positions come from the original photos.  Staff marked the inspection area and, for the fridge and sink, the front edge. Recommendations use object locations and the hotel’s placement rules. Staff should review any disagreement between a prompt response and the objects located.

The prompts below are translated from Chinese.

## Water bottles in the fridge

Place two bottles side by side on the bottom shelf. Exclude the door rack from the count.

**Inspection prompts**

1. Are there exactly two bottles of water on the bottom shelf of the fridge? Exclude the door rack.
2. Is there a bottle of water in the door rack?

For the paired check, prefix each question with

> Photo A on the left is the reference. Photo B on the right shows the room. Use A as a guide and assess only B.

| A · Reference | B · Room photo | Finding and action |
|---|---|---|
| <a href="../../assets/cases/hotel-inspection/13071.png"><img width="180" src="../../assets/cases/hotel-inspection/13071.png" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13070.png"><img width="180" src="../../assets/cases/hotel-inspection/13070.png" alt="B · Room photo 01"></a> | **One bottle in the door** <br>1 bottle located on the bottom shelf<br>Only one bottle was located on the bottom shelf. Check the door rack and move the other bottle back if found. |
| <a href="../../assets/cases/hotel-inspection/13071.png"><img width="180" src="../../assets/cases/hotel-inspection/13071.png" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13069.png"><img width="180" src="../../assets/cases/hotel-inspection/13069.png" alt="B · Room photo 02"></a> | **Bottles out of line** <br>2 located · Distances to front edge 142.6 / 82.6 px<br>Align the bottles side by side and retake the photo. |
| <a href="../../assets/cases/hotel-inspection/13071.png"><img width="180" src="../../assets/cases/hotel-inspection/13071.png" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13071.png"><img width="180" src="../../assets/cases/hotel-inspection/13071.png" alt="B · Room photo 03 · Also used as the reference"></a> | **Bottles aligned** Also used as the reference<br>2 located<br>Leave both bottles in place. |

## Tumblers by the sink

Place two tumblers side by side, with their bases about the same distance from the front edge.

**Inspection prompts**

1. Are two tumblers visible beside the sink?
2. Is one tumbler noticeably farther forward than the other?

For the paired check, prefix each question with

> Photo A on the left is the reference. Photo B on the right shows the room. Use A as a guide and assess only B.

| A · Reference | B · Room photo | Finding and action |
|---|---|---|
| <a href="../../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13085.jpg" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13080.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13080.jpg" alt="B · Room photo 01"></a> | **Tumblers out of line** <br>2 located · Distances to front edge 471.9 / 623.2 px<br>Align the tumblers side by side and retake the photo. |
| <a href="../../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13085.jpg" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13081.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13081.jpg" alt="B · Room photo 02"></a> | **Tumblers aligned** <br>2 located<br>Leave both tumblers in place. |
| <a href="../../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13085.jpg" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/13085.jpg"><img width="180" src="../../assets/cases/hotel-inspection/13085.jpg" alt="B · Room photo 03 · Also used as the reference"></a> | **Tumblers aligned** Also used as the reference<br>2 located<br>Leave both tumblers in place. |

## Pump bottles on the shower shelf

Group three white pump bottles together with roughly even spacing.

**Inspection prompts**

1. Are there exactly three white pump bottles on the shelf?
2. Is one pump bottle noticeably farther away from the other two?

For the paired check, prefix each question with

> Photo A on the left is the reference. Photo B on the right shows the room. Use A as a guide and assess only B.

| A · Reference | B · Room photo | Finding and action |
|---|---|---|
| <a href="../../assets/cases/hotel-inspection/13079.png"><img width="180" src="../../assets/cases/hotel-inspection/13079.png" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/S1.png"><img width="180" src="../../assets/cases/hotel-inspection/S1.png" alt="B · Room photo 01"></a> | **Only two located** <br>2 located<br>Check which product is missing and restore the set of three. |
| <a href="../../assets/cases/hotel-inspection/13079.png"><img width="180" src="../../assets/cases/hotel-inspection/13079.png" alt="A · Reference"></a> | <a href="../../assets/cases/hotel-inspection/S2.png"><img width="180" src="../../assets/cases/hotel-inspection/S2.png" alt="B · Room photo 02"></a> | **Uneven spacing** <br>3 located · Adjacent gaps 353.0 / 116.5 px<br>All three are present. Move the separated bottle closer to the others and retake the photo. |

Open a photo to enlarge it. Distances are in image pixels. One fridge photo and one sink photo also serve as references. These examples illustrate the workflow and do not establish accuracy at other hotels.

## Bedding inspection · Possible hair

With the check limited to bedding, Fold-X flagged possible hair at two timestamps. Housekeeping staff can enlarge each marked area to decide whether it needs cleaning.

| Step | Video frame |
|---|---|
| Scope · Bedding only | [![Scope · Bedding only](../../assets/cases/fine-detail/scope.jpg)](../../assets/cases/fine-detail/scope.jpg) |
| Detection · Two timestamps flagged | [![Detection · Two timestamps flagged](../../assets/cases/fine-detail/candidates.jpg)](../../assets/cases/fine-detail/candidates.jpg) |
| Review · Magnified view of possible hair | [![Review · Magnified view of possible hair](../../assets/cases/fine-detail/detail.jpg)](../../assets/cases/fine-detail/detail.jpg) |

[Case 06 · Fine-detail inspection](06-fine-detail.md) · These frames come from the separate video in Case 06. Both timestamps may show the same spot, so a person needs to verify the finding.

**Related capabilities**　[03 · Visual search by description](03-visual.md) · [04 · Visual search by example](04-image-search.md) · [05 · Interpreting visual details](05-art.md) · [06 · Fine-detail inspection](06-fine-detail.md)
