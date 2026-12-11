# JP23. Two Sum Problem in JavaScript

**Interview Answer (Simple):**
Use a `seen` map/object to store each number's index as you loop. For each number, check if `target - nums[i]` already exists in `seen`; if yes, return both indices in $O(n)$ time.

**Code:**
```javascript
function twoSum(nums, target) {
  let seen = {};

  for (let i = 0; i < nums.length; i++) {
    let needed = target - nums[i];
    if (seen[needed] !== undefined) {
      return [seen[needed], i];
    }
    seen[nums[i]] = i;
  }
  return [];
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

**Hindi Summary:**
Ek `seen` object mein har number aur uska index store karte hain; har element par check karte hain ki `target - nums[i]` pehle se `seen` mein hai ya nahi — milte hi dono indices return kar dete hain.
