# count-vowel-substrings-of-a-string
class Solution {
public:
    int countVowelSubstrings(string word) {
        int count = 0;

        for(int i = 0; i < word.length(); i++){

            int a=0,e=0,ii=0,o=0,u=0;

            for(int j = i; j < word.length(); j++){

                if(word[j]!='a' && word[j]!='e' && 
                   word[j]!='i' && word[j]!='o' && 
                   word[j]!='u')
                    break;

                if(word[j]=='a') a=1;
                if(word[j]=='e') e=1;
                if(word[j]=='i') ii=1;
                if(word[j]=='o') o=1;
                if(word[j]=='u') u=1;

                if(a && e && ii && o && u)
                    count++;
            }
        }

        return count;
    }
};
