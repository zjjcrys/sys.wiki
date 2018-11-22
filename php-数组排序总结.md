二维数组排序
usort($data, function ($a, $b) {
    return $a['kid'] - $b['kid'];
});