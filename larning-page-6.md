4/9

## 問A: Remaining Balls

* 問題 => https://atcoder.jp/contests/abc154/tasks/abc154_a

* コード => https://github.com/showma0734/atcoder_beginner154/blob/master/A.rb

```
def valid?(s, a, t, b, u)
  return false unless [s, t, u].all?{|obj| obj.is_a?(String)}
  return false unless [a, b].all?{|obj| obj.is_a?(Integer)}
  return false if s == t
  return false unless s == u || t == u
  _s, _t, _u = s, t, u
  return false if [s, t, u].map{|str| str.downcase } != [_s, _t, _u]
  return false if s.length < 1 || s.length > 10
  return false if t.length < 1 || t.length > 10
  return false if a < 1 || a > 10
  return false if b < 1 || b > 10
  true
end

def remaining_ball(s, a, t, b, u)
  return nil unless valid?(s, a, t, b, u)
  s == u ? a -= 1 : b -= 1
  "#{a} #{b}"
end
```

* 制約の多いコードであり、小文字の制約は一度小文字の状態の値を変数に代入し、downcaseを用いて調べた。

## 問B: I miss you... 

* 問題 => https://atcoder.jp/contests/abc154/tasks/abc154_b

* コード => https://github.com/showma0734/atcoder_beginner154/blob/master/B.rb

```
def valid?(s)
  return false unless s.is_a?(String)
  return false if s.downcase != s 
  return false if s.downcase == s.upcase
  return false if s.length < 1 || s.length > 100
  true
end

def miss_you(s)
  return nil unless valid?(s)
  s.gsub(/[a-z]/,"x")
end
```
* gsub(/[a-z]/,x)で全ての英語をxに変換した。

## 問C: Distinct or Not

* 問題 => https://atcoder.jp/contests/abc154/tasks/abc154_c

* コード =>  https://github.com/showma0734/atcoder_beginner154/blob/master/C.rb

```
def valid?(n, *as)
  return false unless n.is_a?(Integer)
  return false unless as.all?{|obj| obj.is_a?(Integer)}
  return false if n < 2 || n > 100
  return false if as.any?{|num| num < 1 || num > 10**9}
  return false if n != as.length
  true
end

def distinct_not(n, *as)
  return nil unless valid?(n, *as)
  as == as.uniq ? "YES" : "NO"
end

```

* uniqで重複した値を取り除き、元の値と比べてそのlengthが変わっているかを調べさせた。