It seems to only check a rather sparse area of positions in a radius about 23-24.  Nicymike had mentioned something about this.  The check is for any map tiles owned by other players, not buildings specifically.  The logic makes sense at its face, because an uncontested military building claims enough tiles that it would be certain to be detected by this array of positions, however when borders are contested it is possible for an enemy building to hold a small enough area that it fits between these check pos and by missed.  I will probably make this check every pos, or perhaps create a version that checks a denser array of positions

![forkserf_get_threat_level_checked_pos](https://user-images.githubusercontent.com/45954803/209238256-a0bd3af4-2ead-42c2-b9b4-135c9e0d497e.png)



  const int border_check_offsets[] = {
    31,  32,  33,  34,  35,  36,  37,  38,  39,  40,  41,  42,
    100, 101, 102, 103, 104, 105, 106, 107, 108,
    259, 260, 261, 262, 263, 264,
    241, 242, 243, 244, 245, 246,
    217, 218, 219, 220, 221, 222, 223, 224, 225, 226, 227, 228,
    247, 248, 249, 250, 251, 252,
    -1,

    265, 266, 267, 268, 269, 270, 271, 272, 273, 274, 275, 276,
    -1,

    277, 278, 279, 280, 281, 282, 283, 284, 285, 286, 287, 288,
    289, 290, 291, 292, 293, 294,
    -1
  };