```js
function findLongestSubstring(text) {
    let lastSeen = {};
    let left = 0;
    let maxLength = 0;
    let startIndex = 0; // Start index of the longest substring found

    for (let right = 0; right < text.length; right++) {
        let currentChar = text[right];

        if (currentChar in lastSeen && lastSeen[currentChar] >= left) {
            left = lastSeen[currentChar] + 1;
        }

        lastSeen[currentChar] = right;

        if (right - left + 1 > maxLength) {
            maxLength = right - left + 1;
            startIndex = left;
        }
        
        maxLength = Math.max(maxLength, right - left + 1);
    }

    const longestSubstring = text.substring(startIndex, startIndex + maxLength);

    return { length: maxLength, text: longestSubstring };
}
```