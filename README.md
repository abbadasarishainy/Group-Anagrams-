# Group-Anagrams
Group Anagrams 
class Solution(object):
    def groupAnagrams(self, strs):
        """
        :type strs: List[str]
        :rtype: List[List[str]]
        """
        from collections import defaultdict

        groups = defaultdict(list)

        for s in strs:
            # sorted word ni key ga vadadam
            key = "".join(sorted(s))
            groups[key].append(s)

        return list(groups.values())