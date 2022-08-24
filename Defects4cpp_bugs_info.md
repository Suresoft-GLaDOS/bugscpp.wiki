
<details><summary><strong>coreutils_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|coreutils|1|1|1|1|1|2|
<p><strong>At src/split.c</strong></p>

```patch
@@ -982,7 +982,7 @@ bytes_chunk_extract (uintmax_t k, uintmax_t n, char *buf, size_t bufsize,
   start = (k - 1) * (file_size / n);
   end = (k == n) ? file_size : k * (file_size / n);
-  if (start < initial_read)
+  if (initial_read != SIZE_MAX || start < initial_read)
     {
       memmove (buf, buf + start, initial_read - start);
       initial_read -= start;

```

</div></details>
<details><summary><strong>coreutils_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|coreutils|2|1|1|1|1|2|
<p><strong>At src/pr.c</strong></p>

```patch
@@ -1233,7 +1233,7 @@ init_parameters (int number_of_files)
         }
       /* It's rather pointless to define a TAB separator with column
          alignment */
-      else if (!join_lines && col_sep_length == 1 && *col_sep_string == '\t')
+      else if (!join_lines && *col_sep_string == '\t')
         col_sep_string = column_separator;
       truncate_lines = true;

```

</div></details>
<details><summary><strong>cpp_peglib_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|1|1|0|1|1|1|
<p><strong>At peglib.h</strong></p>

```patch
@@ -3445,7 +3445,6 @@ private:
           log(line.first, line.second,
               "Ignore operator cannot be applied to '" + rule.name + "'.");
         }
-        ret = false;
       }
     }

```

</div></details>
<details><summary><strong>cpp_peglib_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|2|1|1|6|1|7|
<p><strong>At peglib.h</strong></p>

```patch
@@ -2477,12 +2477,7 @@ inline size_t Holder::parse_core(const char *s, size_t n, SemanticValues &sv,
   // Macro reference
   // TODO: need packrat support
-  if (outer_->is_macro) {
-    c.rule_stack.push_back(outer_);
-    auto len = ope_->parse(s, n, sv, c, dt);
-    c.rule_stack.pop_back();
-    return len;
-  }
+  if (outer_->is_macro) { return ope_->parse(s, n, sv, c, dt); }
   size_t len;
   any val;

```

</div></details>
<details><summary><strong>cpp_peglib_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|3|1|1|1|1|2|
<p><strong>At peglib.h</strong></p>

```patch
@@ -3937,7 +3937,7 @@ public:
   template <typename T = Ast> parser &enable_ast() {
     for (auto &x : *grammar_) {
       auto &rule = x.second;
-      if (!rule.action) { add_ast_action<T>(rule); }
+      if (!rule.action) { add_ast_action(rule); }
     }
     return *this;
   }

```

</div></details>
<details><summary><strong>cpp_peglib_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|4|1|1|1|1|2|
<p><strong>At peglib.h</strong></p>

```patch
@@ -2498,7 +2498,7 @@ inline void LinkReferences::visit(Reference& ope) {
     }
     // Check if the reference is a definition rule
-    if (!found_param && grammar_.count(ope.name_)) {
+    if (grammar_.count(ope.name_)) {
         auto& rule = grammar_.at(ope.name_);
         ope.rule_ = &rule;
     }

```

</div></details>
<details><summary><strong>cpp_peglib_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|5|1|0|3|1|3|
<p><strong>At peglib.h</strong></p>

```patch
@@ -2374,9 +2374,6 @@ inline void DetectLeftRecursion::visit(Reference& ope) {
         refs_.insert(ope.name_);
         if (ope.rule_) {
             ope.rule_->accept(*this);
-            if (done_ == false) {
-                return;
-            }
         }
     }
     done_ = true;

```

</div></details>
<details><summary><strong>cpp_peglib_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|6|1|0|3|1|3|
<p><strong>At peglib.h</strong></p>

```patch
@@ -2029,9 +2029,6 @@ inline void AssignIDToDefinition::visit(Holder& ope) {
 inline void AssignIDToDefinition::visit(Reference& ope) {
     if (ope.rule_) {
-        for (auto arg: ope.args_) {
-            arg->accept(*this);
-        }
         ope.rule_->accept(*this);
     }
 }

```

</div></details>
<details><summary><strong>cpp_peglib_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|7|1|0|1|1|1|
<p><strong>At peglib.h</strong></p>

```patch
@@ -245,7 +245,6 @@ struct SemanticValues : protected std::vector<any>
     // Line number and column at which the matched string is
     std::pair<size_t, size_t> line_info() const {
-        return peg::line_info(ss, s_);
     }
     // Choice number (0 based index)

```

</div></details>
<details><summary><strong>cpp_peglib_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|8|1|1|1|1|2|
<p><strong>At peglib.h</strong></p>

```patch
@@ -1588,7 +1588,7 @@ private:
         g["Identifier"] <= seq(g["IdentCont"], g["Spacing"]);
         g["IdentCont"]  <= seq(g["IdentStart"], zom(g["IdentRest"]));
-        g["IdentStart"] <= cls("a-zA-Z_\x80-\xff");
+        g["IdentStart"] <= cls("a-zA-Z_");
         g["IdentRest"]  <= cho(g["IdentStart"], cls("0-9"));
         g["Literal"]    <= cho(seq(cls("'"), anc(zom(seq(npd(cls("'")), g["Char"]))), cls("'"), g["Spacing"]),

```

</div></details>
<details><summary><strong>cpp_peglib_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|9|1|0|8|2|8|
<p><strong>At peglib.h</strong></p>

```patch
@@ -1227,10 +1227,6 @@ inline size_t Holder::parse(const char* s, size_t n, SemanticValues& sv, Context
     c.packrat(s, outer_->id, len, val, [&](any& val) {
         auto& chldsv = c.push();
-        if (outer_->before) {
-            outer_->before(dt);
-        }
-
         const auto& rule = *ope_;
         len = rule.parse(s, n, chldsv, c, dt);
@@ -1257,10 +1253,6 @@ inline size_t Holder::parse(const char* s, size_t n, SemanticValues& sv, Context
             }
         }
-        if (outer_->after) {
-            outer_->after(dt);
-        }
-
         c.pop();
     });

```

</div></details>
<details><summary><strong>cpp_peglib_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cpp_peglib|10|1|0|1|1|1|
<p><strong>At test/test2.cc</strong></p>

```patch
@@ -331,7 +331,6 @@ TEST_CASE("Packrat parser test with precedence expression parser", "[packrat]")
     Atom        <- _? Number _?
     Number      <- [0-9]+
     Operator    <- '+' / '-' / '*' / '/'
-    _           <- ' '+
   )");
   bool ret = parser;

```

</div></details>
<details><summary><strong>cppcheck_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|1|1|6|14|1|20|
<p><strong>At lib/checkleakautovar.cpp</strong></p>

```patch
@@ -930,21 +930,13 @@ void CheckLeakAutoVar::ret(const Token *tok, const VarInfo &varInfo)
         if (var) {
             bool used = false;
             for (const Token *tok2 = tok; tok2; tok2 = tok2->next()) {
-                if (tok2->str() == ";" || Token::simpleMatch(tok2, "return ;"))
+                if (tok2->str() == ";")
                     break;
-                if (!Token::Match(tok2, "return|(|{|,"))
-                    continue;
-
-                tok2 = tok2->next();
-                while (tok2 && tok2->isCast() && (tok2->valueType()->pointer || (tok2->valueType()->typeSize(*mSettings) >= mSettings->sizeof_pointer)))
-                    tok2 = tok2->astOperand2() ? tok2->astOperand2() : tok2->astOperand1();
-                if (Token::Match(tok2, "%varid%", varid))
-                    tok2 = tok2->next();
-                else if (Token::Match(tok2, "& %varid% . %name%", varid))
-                    tok2 = tok2->tokAt(4);
-                else
-                    continue;
-                if (Token::Match(tok2, "[});,]")) {
+                if (Token::Match(tok2, "return|(|{|, %varid% [});,]", varid)) {
+                    used = true;
+                    break;
+                }
+                if (Token::Match(tok2, "return|(|{|, & %varid% . %name% [});,]", varid)) {
                     used = true;
                     break;
                 }

```

</div></details>
<details><summary><strong>cppcheck_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|2|1|0|2|1|2|
<p><strong>At lib/checkother.cpp</strong></p>

```patch
@@ -443,8 +443,6 @@ void CheckOther::checkRedundantAssignment()
                             return ChildrenToVisit::none;
                         if (Token::Match(rhs, "%str%|%num%|%name%") && !rhs->varId())
                             return ChildrenToVisit::none;
-                        if (Token::Match(rhs, ":: %name%") && rhs->hasKnownIntValue())
-                            return ChildrenToVisit::none;
                         if (rhs->isCast())
                             return ChildrenToVisit::op2;
                         trivial = false;

```

</div></details>
<details><summary><strong>cppcheck_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|3|2|2|40|3|42|
<p><strong>At lib/forwardanalyzer.cpp</strong></p>

```patch
@@ -211,8 +211,6 @@ struct ForwardTraversal {
     Progress updateLoop(Token* endBlock, Token* condTok, Token* initTok = nullptr, Token* stepTok = nullptr) {
         ForwardAnalyzer::Action bodyAnalysis = analyzeScope(endBlock);
         ForwardAnalyzer::Action allAnalysis = bodyAnalysis;
-        if (condTok)
-            allAnalysis |= analyzeRecursive(condTok);
         if (initTok)
             allAnalysis |= analyzeRecursive(initTok);
         if (stepTok)
@@ -424,13 +422,9 @@ struct ForwardTraversal {
                 tok = endBlock;
             } else if (Token::simpleMatch(tok, "do {")) {
                 Token* endBlock = tok->next()->link();
-                Token* condTok = Token::simpleMatch(endBlock, "} while (") ? endBlock->tokAt(2)->astOperand2() : nullptr;
-                if (updateLoop(endBlock, condTok) == Progress::Break)
+                if (updateLoop(endBlock, nullptr) == Progress::Break)
                     return Progress::Break;
-                if (condTok)
-                    tok = endBlock->linkAt(2)->next();
-                else
-                    tok = endBlock;
+                tok = endBlock;
             } else if (Token::Match(tok, "assert|ASSERT (")) {
                 const Token* condTok = tok->next()->astOperand2();
                 bool checkThen, checkElse;

```
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -790,38 +790,6 @@ static void setTokenValue(Token* tok, const ValueFlow::Value &value, const Setti
         }
     }
-    // increment
-    else if (parent->str() == "++") {
-        for (const ValueFlow::Value &val : tok->values()) {
-            if (!val.isIntValue() && !val.isFloatValue())
-                continue;
-            ValueFlow::Value v(val);
-            if (parent == tok->previous()) {
-                if (v.isIntValue())
-                    v.intvalue = v.intvalue + 1;
-                else
-                    v.floatValue = v.floatValue + 1.0;
-            }
-            setTokenValue(parent, v, settings);
-        }
-    }
-
-    // decrement
-    else if (parent->str() == "--") {
-        for (const ValueFlow::Value &val : tok->values()) {
-            if (!val.isIntValue() && !val.isFloatValue())
-                continue;
-            ValueFlow::Value v(val);
-            if (parent == tok->previous()) {
-                if (v.isIntValue())
-                    v.intvalue = v.intvalue - 1;
-                else
-                    v.floatValue = v.floatValue - 1.0;
-            }
-            setTokenValue(parent, v, settings);
-        }
-    }
-
     // Array element
     else if (parent->str() == "[" && parent->isBinaryOp()) {
         for (const ValueFlow::Value &value1 : parent->astOperand1()->values()) {

```

</div></details>
<details><summary><strong>cppcheck_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|4|1|1|1|1|2|
<p><strong>At lib/checkfunctions.cpp</strong></p>

```patch
@@ -338,7 +338,7 @@ static const Token *checkMissingReturnScope(const Token *tok, const Library &lib
             return nullptr;
         if (tok->str() == "goto" && !isForwardJump(tok))
             return nullptr;
-        if (Token::Match(tok, "%name% (") && !library.isnotnoreturn(tok))
+        if (Token::Match(tok, "%name% (") && library.isnoreturn(tok))
             return nullptr;
         if (Token::Match(tok, "[;{}] %name% :"))
             return tok;

```

</div></details>
<details><summary><strong>cppcheck_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|5|1|0|5|1|5|
<p><strong>At lib/astutils.cpp</strong></p>

```patch
@@ -254,11 +254,6 @@ bool isTemporary(bool cpp, const Token* tok, const Library* library, bool unknow
             return unknown;
         }
     }
-    if (tok->isCast())
-        return false;
-    // Currying a function is unknown in cppcheck
-    if (Token::simpleMatch(tok, "(") && Token::simpleMatch(tok->astOperand1(), "("))
-        return unknown;
     return true;
 }

```

</div></details>
<details><summary><strong>cppcheck_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|6|1|1|4|1|5|
<p><strong>At lib/checkuninitvar.cpp</strong></p>

```patch
@@ -753,10 +753,7 @@ bool CheckUninitVar::checkScopeForVariable(const Token *tok, const Variable& var
                     return true;
                 }
-                if (Token::Match(tok->previous(), "[(,] %name% [,)]"))
-                    return true;
-
-                if (Token::Match(tok->previous(), "= %var% . %var% ;") && membervar == tok->strAt(2))
+                else if (Token::Match(tok->previous(), "[(,] %name% [,)]"))
                     return true;
             } else {

```

</div></details>
<details><summary><strong>cppcheck_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|7|1|0|4|1|4|
<p><strong>At lib/tokenize.cpp</strong></p>

```patch
@@ -5037,10 +5037,6 @@ void Tokenizer::removeMacrosInGlobalScope()
             if (tok2 && tok2->str() == "(")
                 tok2 = tok2->link()->next();
-            // Several unknown macros...
-            while (Token::Match(tok2, "%type% (") && tok2->isUpperCaseName())
-                tok2 = tok2->linkAt(1)->next();
-
             if (Token::Match(tok, "%name% (") && Token::Match(tok2, "%name% *|&|::|<| %name%") && !Token::Match(tok2, "namespace|class|struct|union"))
                 unknownMacroError(tok);

```

</div></details>
<details><summary><strong>cppcheck_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|8|1|1|1|1|2|
<p><strong>At lib/astutils.cpp</strong></p>

```patch
@@ -1578,7 +1578,7 @@ bool isLikelyStreamRead(bool cpp, const Token *op)
     const Token *parent = op;
     while (parent->astParent() && parent->astParent()->str() == op->str())
         parent = parent->astParent();
-    if (parent->astParent() && !Token::Match(parent->astParent(), "%oror%|&&|(|,|.|!"))
+    if (parent->astParent() && !Token::Match(parent->astParent(), "%oror%|&&|(|,|!"))
         return false;
     if (op->str() == "&" && parent->astParent())
         return false;

```

</div></details>
<details><summary><strong>cppcheck_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|9|1|1|1|1|2|
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -3063,7 +3063,7 @@ std::vector<LifetimeToken> getLifetimeTokens(const Token* tok, ValueFlow::Value:
                 }
             }
             return result;
-        } else if (Token::Match(tok->tokAt(-2), ". %name% (") && tok->tokAt(-2)->originalName() != "->" && astIsContainer(tok->tokAt(-2)->astOperand1())) {
+        } else if (Token::Match(tok->tokAt(-2), ". %name% (") && astIsContainer(tok->tokAt(-2)->astOperand1())) {
             const Library::Container* library = getLibraryContainer(tok->tokAt(-2)->astOperand1());
             Library::Container::Yield y = library->getYield(tok->previous()->str());
             if (y == Library::Container::Yield::AT_INDEX || y == Library::Container::Yield::ITEM) {

```

</div></details>
<details><summary><strong>cppcheck_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|10|1|1|1|1|2|
<p><strong>At lib/symboldatabase.cpp</strong></p>

```patch
@@ -1955,7 +1955,7 @@ const Token * Variable::declEndToken() const
 {
     Token const * declEnd = typeStartToken();
     while (declEnd && !Token::Match(declEnd, "[;,)={]")) {
-        if (declEnd->link() && Token::Match(declEnd,"(|[|<"))
+        if (declEnd->link() && Token::Match(declEnd,"(|["))
             declEnd = declEnd->link();
         declEnd = declEnd->next();
     }

```

</div></details>
<details><summary><strong>cppcheck_11</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|11|1|1|1|1|2|
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -5858,7 +5858,7 @@ static bool isContainerSizeChangedByFunction(const Token *tok, int depth = 20)
     if (!ftok)
         return false; // not a function => variable not changed
     const Function * fun = ftok->function();
-    if (fun && !fun->hasVirtualSpecifier()) {
+    if (fun) {
         const Variable *arg = fun->getArgumentVar(narg);
         if (arg) {
             if (!arg->isReference() && !addressOf)

```

</div></details>
<details><summary><strong>cppcheck_12</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|12|1|3|26|2|29|
<p><strong>At lib/checkstl.cpp</strong></p>

```patch
@@ -59,11 +59,6 @@ static const struct CWE CWE825(825U);   // Expired Pointer Dereference
 static const struct CWE CWE833(833U);   // Deadlock
 static const struct CWE CWE834(834U);   // Excessive Iteration
-static bool isElementAccessYield(const Library::Container::Yield& yield)
-{
-    return yield == Library::Container::Yield::ITEM || yield == Library::Container::Yield::AT_INDEX;
-}
-
 void CheckStl::outOfBounds()
 {
     for (const Scope *function : mTokenizer->getSymbolDatabase()->functionScopes) {
@@ -81,27 +76,9 @@ void CheckStl::outOfBounds()
                     continue;
                 if (!value.errorSeverity() && !mSettings->isEnabled(Settings::WARNING))
                     continue;
-                if (Token::Match(parent, ". %name% (") && isElementAccessYield(container->getYield(parent->strAt(1)))) {
-                    if (value.intvalue == 0) {
-                        outOfBoundsError(parent->tokAt(2), tok->expressionString(), &value, parent->strAt(1), nullptr);
-                        continue;
-                    }
-                    const Token* indexTok = parent->tokAt(2)->astOperand2();
-                    if (!indexTok)
-                        continue;
-                    const ValueFlow::Value *indexValue = indexTok ? indexTok->getMaxValue(false) : nullptr;
-                    if (indexValue && indexValue->intvalue >= value.intvalue) {
-                        outOfBoundsError(parent, tok->expressionString(), &value, indexTok->expressionString(), indexValue);
-                        continue;
-                    }
-                    if (mSettings->isEnabled(Settings::WARNING)) {
-                        indexValue = indexTok ? indexTok->getMaxValue(true) : nullptr;
-                        if (indexValue && indexValue->intvalue >= value.intvalue) {
-                            outOfBoundsError(parent, tok->expressionString(), &value, indexTok->expressionString(), indexValue);
-                            continue;
-                        }
-                    }
-
+                if (value.intvalue == 0 && Token::Match(parent, ". %name% (") && container->getYield(parent->strAt(1)) == Library::Container::Yield::ITEM) {
+                    outOfBoundsError(parent->tokAt(2), tok->expressionString(), &value, parent->strAt(1), nullptr);
+                    continue;
                 }
                 if (Token::Match(tok, "%name% . %name% (") && container->getYield(tok->strAt(2)) == Library::Container::Yield::START_ITERATOR) {
                     const Token *fparent = tok->tokAt(3)->astParent();

```

</div></details>
<details><summary><strong>cppcheck_13</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|13|1|4|6|4|10|
<p><strong>At lib/reverseanalyzer.cpp</strong></p>

```patch
@@ -78,6 +78,8 @@ struct ReverseTraversal {
         int opSide = 0;
         for (; tok && tok->astParent(); tok = tok->astParent()) {
             Token* parent = tok->astParent();
+            if (tok != parent->astOperand2())
+                continue;
             if (Token::simpleMatch(parent, ":")) {
                 if (astIsLHS(tok))
                     opSide = 1;
@@ -86,8 +88,6 @@ struct ReverseTraversal {
                 else
                     opSide = 0;
             }
-            if (tok != parent->astOperand2())
-                continue;
             if (!Token::Match(parent, "%oror%|&&|?"))
                 continue;
             Token* condTok = parent->astOperand1();
@@ -103,9 +103,9 @@ struct ReverseTraversal {
             }
             if (parent->str() == "?") {
-                if (checkElse && opSide == 1)
+                if (!checkElse && opSide == 1)
                     return parent;
-                if (checkThen && opSide == 2)
+                if (!checkThen && opSide == 2)
                     return parent;
             }
             if (!checkThen && parent->str() == "&&")
@@ -128,8 +128,6 @@ struct ReverseTraversal {
                 break;
             if (Token::Match(tok, "%name% :"))
                 break;
-            if (Token::simpleMatch(tok, ":"))
-                continue;
             // Evaluate LHS of assignment before RHS
             if (Token* assignTok = assignExpr(tok)) {
                 // If assignTok has broken ast then stop

```

</div></details>
<details><summary><strong>cppcheck_14</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|14|1|4|34|2|38|
<p><strong>At lib/checkother.cpp</strong></p>

```patch
@@ -1987,15 +1987,7 @@ void CheckOther::checkDuplicateExpression()
             if (tok->isOp() && tok->astOperand1() && !Token::Match(tok, "+|*|<<|>>|+=|*=|<<=|>>=")) {
                 if (Token::Match(tok, "==|!=|-") && astIsFloat(tok->astOperand1(), true))
                     continue;
-                const bool followVar = !isConstVarExpression(tok) || Token::Match(tok, "%comp%|%oror%|&&");
-                if (isSameExpression(mTokenizer->isCPP(),
-                                     true,
-                                     tok->astOperand1(),
-                                     tok->astOperand2(),
-                                     mSettings->library,
-                                     true,
-                                     followVar,
-                                     &errorPath)) {
+                if (isSameExpression(mTokenizer->isCPP(), true, tok->astOperand1(), tok->astOperand2(), mSettings->library, true, true, &errorPath)) {
                     if (isWithoutSideEffects(mTokenizer->isCPP(), tok->astOperand1())) {
                         const bool assignment = tok->str() == "=";
                         if (assignment && warningEnabled)
@@ -2013,39 +2005,17 @@ void CheckOther::checkDuplicateExpression()
                             duplicateExpressionError(tok->astOperand1(), tok->astOperand2(), tok, errorPath);
                         }
                     }
-                } else if (tok->str() == "=" && Token::simpleMatch(tok->astOperand2(), "=") &&
-                           isSameExpression(mTokenizer->isCPP(),
-                                            false,
-                                            tok->astOperand1(),
-                                            tok->astOperand2()->astOperand1(),
-                                            mSettings->library,
-                                            true,
-                                            false)) {
+                } else if (tok->str() == "=" && Token::simpleMatch(tok->astOperand2(), "=") && isSameExpression(mTokenizer->isCPP(), false, tok->astOperand1(), tok->astOperand2()->astOperand1(), mSettings->library, true, false)) {
                     if (warningEnabled && isWithoutSideEffects(mTokenizer->isCPP(), tok->astOperand1())) {
                         selfAssignmentError(tok, tok->astOperand1()->expressionString());
                     }
                 } else if (styleEnabled &&
-                           isOppositeExpression(mTokenizer->isCPP(),
-                                                tok->astOperand1(),
-                                                tok->astOperand2(),
-                                                mSettings->library,
-                                                false,
-                                                true,
-                                                &errorPath) &&
+                           isOppositeExpression(mTokenizer->isCPP(), tok->astOperand1(), tok->astOperand2(), mSettings->library, false, true, &errorPath) &&
                            !Token::Match(tok, "=|-|-=|/|/=") &&
                            isWithoutSideEffects(mTokenizer->isCPP(), tok->astOperand1())) {
                     oppositeExpressionError(tok, errorPath);
                 } else if (!Token::Match(tok, "[-/%]")) { // These operators are not associative
-                    if (styleEnabled && tok->astOperand2() && tok->str() == tok->astOperand1()->str() &&
-                        isSameExpression(mTokenizer->isCPP(),
-                                         true,
-                                         tok->astOperand2(),
-                                         tok->astOperand1()->astOperand2(),
-                                         mSettings->library,
-                                         true,
-                                         followVar,
-                                         &errorPath) &&
-                        isWithoutSideEffects(mTokenizer->isCPP(), tok->astOperand2()))
+                    if (styleEnabled && tok->astOperand2() && tok->str() == tok->astOperand1()->str() && isSameExpression(mTokenizer->isCPP(), true, tok->astOperand2(), tok->astOperand1()->astOperand2(), mSettings->library, true, true, &errorPath) && isWithoutSideEffects(mTokenizer->isCPP(), tok->astOperand2()))
                         duplicateExpressionError(tok->astOperand2(), tok->astOperand1()->astOperand2(), tok, errorPath);
                     else if (tok->astOperand2() && isConstExpression(tok->astOperand1(), mSettings->library, true, mTokenizer->isCPP())) {
                         const Token *ast1 = tok->astOperand1();

```

</div></details>
<details><summary><strong>cppcheck_15</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|15|1|1|5|1|6|
<p><strong>At lib/checkunusedvar.cpp</strong></p>

```patch
@@ -1180,11 +1180,7 @@ void CheckUnusedVar::checkFunctionVariableUsage()
             if (iteratorToken && iteratorToken->variable() && iteratorToken->variable()->typeEndToken()->str().find("iterator") != std::string::npos)
                 continue;
-            const Token *op1tok = tok->astOperand1();
-            while (Token::Match(op1tok, ".|[|*"))
-                op1tok = op1tok->astOperand1();
-
-            const Variable *op1Var = op1tok ? op1tok->variable() : nullptr;
+            const Variable *op1Var = tok->astOperand1() ? tok->astOperand1()->variable() : nullptr;
             if (op1Var && op1Var->isReference() && op1Var->nameToken() != tok->astOperand1())
                 // todo: check references
                 continue;

```

</div></details>
<details><summary><strong>cppcheck_16</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|16|1|2|7|3|9|
<p><strong>At lib/forwardanalyzer.cpp</strong></p>

```patch
@@ -47,7 +47,7 @@ struct ForwardTraversal {
             if (checkScope(lambdaEndToken).isModified())
                 return Progress::Break;
             if (out)
-                *out = lambdaEndToken->next();
+                *out = lambdaEndToken;
             // Skip class scope
         } else if (tok->str() == "{" && tok->scope() && tok->scope()->isClassOrStruct()) {
             if (out)
@@ -291,9 +291,6 @@ struct ForwardTraversal {
                 if (!analyzer->lowerToPossible())
                     return Progress::Break;
             } else if (tok->link() && tok->str() == "}") {
-                const Scope* scope = tok->scope();
-                if(!scope)
-                    return Progress::Break;
                 if (Token::Match(tok->link()->previous(), ")|else {")) {
                     const bool inElse = Token::simpleMatch(tok->link()->previous(), "else {");
                     const Token* condTok = getCondTokFromEnd(tok);
@@ -308,11 +305,9 @@ struct ForwardTraversal {
                     analyzer->assume(condTok, !inElse, tok);
                     if (Token::simpleMatch(tok, "} else {"))
                         tok = tok->linkAt(2);
-                } else if (scope->type == Scope::eTry) {
+                } else if (Token::simpleMatch(tok->link()->previous(), "try {")) {
                     if (!analyzer->lowerToPossible())
                         return Progress::Break;
-                } else if (scope->type == Scope::eLambda) {
-                    return Progress::Break;
                 } else if (Token::simpleMatch(tok->next(), "else {")) {
                     tok = tok->linkAt(2);
                 }

```

</div></details>
<details><summary><strong>cppcheck_17</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|17|1|8|18|2|26|
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -4321,19 +4321,9 @@ static void valueFlowInferCondition(TokenList* tokenlist,
         } else if (tok->isComparisonOp()) {
             MathLib::bigint val = 0;
             const Token* varTok = nullptr;
-            std::string op = tok->str();
             if (tok->astOperand1()->hasKnownIntValue()) {
                 val = tok->astOperand1()->values().front().intvalue;
                 varTok = tok->astOperand2();
-                // Flip the operator
-                if (op == ">")
-                    op = "<";
-                else if (op == "<")
-                    op = ">";
-                else if (op == ">=")
-                    op = "<=";
-                else if (op == "<=")
-                    op = ">=";
             } else if (tok->astOperand2()->hasKnownIntValue()) {
                 val = tok->astOperand2()->values().front().intvalue;
                 varTok = tok->astOperand1();
@@ -4346,22 +4336,22 @@ static void valueFlowInferCondition(TokenList* tokenlist,
                 continue;
             const ValueFlow::Value* result = nullptr;
             bool known = false;
-            if (op == "==" || op == "!=") {
+            if (Token::Match(tok, "==|!=")) {
                 result = proveNotEqual(varTok->values(), val);
-                known = op == "!=";
-            } else if (op == "<" || op == ">=") {
+                known = tok->str() == "!=";
+            } else if (Token::Match(tok, "<|>=")) {
                 result = proveLessThan(varTok->values(), val);
-                known = op == "<";
+                known = tok->str() == "<";
                 if (!result && !isSaturated(val)) {
                     result = proveGreaterThan(varTok->values(), val - 1);
-                    known = op == ">=";
+                    known = tok->str() == ">=";
                 }
-            } else if (op == ">" || op == "<=") {
+            } else if (Token::Match(tok, ">|<=")) {
                 result = proveGreaterThan(varTok->values(), val);
-                known = op == ">";
+                known = tok->str() == ">";
                 if (!result && !isSaturated(val)) {
                     result = proveLessThan(varTok->values(), val + 1);
-                    known = op == "<=";
+                    known = tok->str() == "<=";
                 }
             }
             if (!result)

```

</div></details>
<details><summary><strong>cppcheck_18</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|18|1|9|31|5|40|
<p><strong>At lib/forwardanalyzer.cpp</strong></p>

```patch
@@ -65,19 +65,12 @@ struct ForwardTraversal {
             return Progress::Continue;
         if (recursion > 10000)
             return Progress::Skip;
-        T* firstOp = tok->astOperand1();
-        T* secondOp = tok->astOperand2();
-        // Evaluate RHS of assignment before LHS
-        if (tok->isAssignmentOp())
-            std::swap(firstOp, secondOp);
-        if (firstOp && traverseRecursive(firstOp, f, traverseUnknown, recursion+1) == Progress::Break)
+        if (tok->astOperand1() && traverseRecursive(tok->astOperand1(), f, traverseUnknown, recursion+1) == Progress::Break)
             return Progress::Break;
-        Progress p = tok->isAssignmentOp() ? Progress::Continue : traverseTok(tok, f, traverseUnknown);
+        Progress p = traverseTok(tok, f, traverseUnknown);
         if (p == Progress::Break)
             return Progress::Break;
-        if (p == Progress::Continue && secondOp && traverseRecursive(secondOp, f, traverseUnknown, recursion+1) == Progress::Break)
-            return Progress::Break;
-        if (tok->isAssignmentOp() && traverseTok(tok, f, traverseUnknown) == Progress::Break)
+        if (p == Progress::Continue && tok->astOperand2() && traverseRecursive(tok->astOperand2(), f, traverseUnknown, recursion+1) == Progress::Break)
             return Progress::Break;
         return Progress::Continue;
     }
@@ -278,7 +271,11 @@ struct ForwardTraversal {
             // Evaluate RHS of assignment before LHS
             if (Token* assignTok = assignExpr(tok)) {
-                if (updateRecursive(assignTok) == Progress::Break)
+                if (updateRecursive(assignTok->astOperand2()) == Progress::Break)
+                    return Progress::Break;
+                if (updateRecursive(assignTok->astOperand1()) == Progress::Break)
+                    return Progress::Break;
+                if (update(assignTok) == Progress::Break)
                     return Progress::Break;
                 tok = nextAfterAstRightmostLeaf(assignTok);
                 if (!tok)
@@ -302,7 +299,7 @@ struct ForwardTraversal {
                     return Progress::Break;
                 if (Token::Match(tok->link()->previous(), ")|else {")) {
                     const bool inElse = Token::simpleMatch(tok->link()->previous(), "else {");
-                    Token* condTok = getCondTokFromEnd(tok);
+                    const Token* condTok = getCondTokFromEnd(tok);
                     if (!condTok)
                         return Progress::Break;
                     if (!condTok->hasKnownIntValue()) {
@@ -311,16 +308,6 @@ struct ForwardTraversal {
                     } else if (condTok->values().front().intvalue == inElse) {
                         return Progress::Break;
                     }
-                    // Handle for loop
-                    Token* stepTok = getStepTokFromEnd(tok);
-                    bool checkThen, checkElse;
-                    std::tie(checkThen, checkElse) = evalCond(condTok);
-                    if (stepTok && !checkElse) {
-                        if (updateRecursive(stepTok) == Progress::Break)
-                            return Progress::Break;
-                        if (updateRecursive(condTok) == Progress::Break)
-                            return Progress::Break;
-                    }
                     analyzer->assume(condTok, !inElse, tok);
                     if (Token::simpleMatch(tok, "} else {"))
                         tok = tok->linkAt(2);
@@ -541,15 +528,6 @@ struct ForwardTraversal {
         return tok->astOperand2()->astOperand2()->astOperand2();
     }
-    static Token* getStepTokFromEnd(Token* tok) {
-        if (!Token::simpleMatch(tok, "}"))
-            return nullptr;
-        Token* end = tok->link()->previous();
-        if (!Token::simpleMatch(end, ")"))
-            return nullptr;
-        return getStepTok(end->link());
-    }
-
 };
 void valueFlowGenericForward(Token* start, const Token* end, const ValuePtr<ForwardAnalyzer>& fa, const Settings* settings)

```

</div></details>
<details><summary><strong>cppcheck_19</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|19|1|2|11|1|13|
<p><strong>At lib/checkautovariables.cpp</strong></p>

```patch
@@ -445,17 +445,8 @@ static bool isDeadTemporary(bool cpp, const Token* tok, const Token* expr, const
 {
     if (!isTemporary(cpp, tok, library))
         return false;
-    if (expr) {
-        if (!precedes(nextAfterAstRightmostLeaf(tok->astTop()), nextAfterAstRightmostLeaf(expr->astTop())))
-            return false;
-        const Token* parent = tok->astParent();
-        // Is in a for loop
-        if (astIsRHS(tok) && Token::simpleMatch(parent, ":") && Token::simpleMatch(parent->astParent(), "(") && Token::simpleMatch(parent->astParent()->previous(), "for (")) {
-            const Token* braces = parent->astParent()->link()->next();
-            if (precedes(braces, expr) && precedes(expr, braces->link()))
-                return false;
-        }
-    }
+    if (expr && !precedes(nextAfterAstRightmostLeaf(tok->astTop()), nextAfterAstRightmostLeaf(expr->astTop())))
+        return false;
     return true;
 }

```

</div></details>
<details><summary><strong>cppcheck_20</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|20|1|18|1|2|19|
<p><strong>At lib/tokenize.cpp</strong></p>

```patch
@@ -3243,7 +3243,7 @@ void Tokenizer::simplifyLabelsCaseDefault()
 void Tokenizer::simplifyCaseRange()
 {
     for (Token* tok = list.front(); tok; tok = tok->next()) {
-        if (Token::Match(tok, "case %num%|%char% ... %num%|%char% :")) {
+        if (Token::Match(tok, "case %num% ... %num% :")) {
             const MathLib::bigint start = MathLib::toLongNumber(tok->strAt(1));
             MathLib::bigint end = MathLib::toLongNumber(tok->strAt(3));
             end = std::min(start + 50, end); // Simplify it 50 times at maximum
@@ -3257,6 +3257,23 @@ void Tokenizer::simplifyCaseRange()
                     tok->insertToken("case");
                 }
             }
+        } else if (Token::Match(tok, "case %char% ... %char% :")) {
+            const char start = tok->strAt(1)[1];
+            const char end = tok->strAt(3)[1];
+            if (start < end) {
+                tok = tok->tokAt(2);
+                tok->str(":");
+                tok->insertToken("case");
+                for (char i = end - 1; i > start; i--) {
+                    tok->insertToken(":");
+                    if (i == '\\') {
+                        tok->insertToken(std::string("\'\\") + i + '\'');
+                    } else {
+                        tok->insertToken(std::string(1, '\'') + i + '\'');
+                    }
+                    tok->insertToken("case");
+                }
+            }
         }
     }
 }

```

</div></details>
<details><summary><strong>cppcheck_21</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|21|1|0|3|1|3|
<p><strong>At lib/clangimport.cpp</strong></p>

```patch
@@ -497,9 +497,6 @@ const ::Type * clangimport::AstNode::addTypeTokens(TokenList *tokenList, const s
         return addTypeTokens(tokenList, str.substr(0, str.find("\':\'") + 1), scope);
     }
-    if (str.compare(0, 16, "'enum (anonymous") == 0)
-        return nullptr;
-
     std::string type;
     if (str.find(" (") != std::string::npos) {
         if (str.find("<") != std::string::npos)

```

</div></details>
<details><summary><strong>cppcheck_22</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|22|1|0|3|1|3|
<p><strong>At lib/checkuninitvar.cpp</strong></p>

```patch
@@ -1163,9 +1163,6 @@ const Token* CheckUninitVar::isVariableUsage(const Token *vartok, bool pointer,
             return nullptr;
         }
     }
-    if (astIsRhs(derefValue) && isLikelyStreamRead(mTokenizer->isCPP(), derefValue->astParent()))
-        return nullptr;
-
     if (mTokenizer->isCPP() && Token::simpleMatch(valueExpr->astParent(), "&") && !valueExpr->astParent()->astParent() && astIsRhs(valueExpr) && Token::Match(valueExpr->astSibling(), "%type%"))
         return nullptr;

```

</div></details>
<details><summary><strong>cppcheck_23</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|23|1|3|26|2|29|
<p><strong>At lib/checkleakautovar.cpp</strong></p>

```patch
@@ -743,31 +743,8 @@ const Token * CheckLeakAutoVar::checkTokenInsideExpression(const Token * const t
                 deallocUseError(tok, tok->str());
             } else if (Token::simpleMatch(tok->tokAt(-2), "= &")) {
                 varInfo->erase(tok->varId());
-            } else {
-                // check if tok is assigned into another variable
-                const Token *rhs = tok;
-                while (rhs->astParent()) {
-                    if (rhs->astParent()->str() == "=")
-                        break;
-                    rhs = rhs->astParent();
-                }
-                if (rhs->varId() == tok->varId()) {
-                    // simple assignment
-                    varInfo->erase(tok->varId());
-                } else if (rhs->str() == "(" && mSettings->library.returnValue(rhs->astOperand1()) != emptyString) {
-                    // #9298, assignment through return value of a function
-                    const std::string &returnValue = mSettings->library.returnValue(rhs->astOperand1());
-                    if (returnValue.compare(0, 3, "arg") == 0) {
-                        int argn;
-                        const Token *func = getTokenArgumentFunction(tok, argn);
-                        if (func) {
-                            const std::string arg = "arg" + std::to_string(argn + 1);
-                            if (returnValue == arg) {
-                                varInfo->erase(tok->varId());
-                            }
-                        }
-                    }
-                }
+            } else if (Token::Match(tok->previous(), "= %var% [;,)]")) {
+                varInfo->erase(tok->varId());
             }
         } else if (Token::Match(tok->previous(), "& %name% = %var% ;")) {
             varInfo->referenced.insert(tok->tokAt(2)->varId());
@@ -782,7 +759,7 @@ const Token * CheckLeakAutoVar::checkTokenInsideExpression(const Token * const t
         if (alloc.type == 0)
             alloc.status = VarInfo::NOALLOC;
         functionCall(tok, openingPar, varInfo, alloc, nullptr);
-        return openingPar;
+        return openingPar->link();
     }
     return nullptr;

```

</div></details>
<details><summary><strong>cppcheck_24</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|24|1|1|1|1|2|
<p><strong>At lib/forwardanalyzer.cpp</strong></p>

```patch
@@ -299,7 +299,7 @@ struct ForwardTraversal {
                     if (!condTok->hasKnownIntValue()) {
                         if (!analyzer->lowerToPossible())
                             return Progress::Break;
-                    } else if (condTok->values().front().intvalue == inElse) {
+                    } else if (condTok->values().front().intvalue == !inElse) {
                         return Progress::Break;
                     }
                     analyzer->assume(condTok, !inElse, tok);

```

</div></details>
<details><summary><strong>cppcheck_25</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|25|1|1|1|1|2|
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -3068,7 +3068,7 @@ static bool isLifetimeBorrowed(const ValueType *vt, const ValueType *vtParent)
         return false;
     if (!vt)
         return false;
-    if (vt->type != ValueType::UNKNOWN_TYPE && vtParent->type != ValueType::UNKNOWN_TYPE && vtParent->container == vt->container) {
+    if (vt->type != ValueType::UNKNOWN_TYPE && vtParent->type != ValueType::UNKNOWN_TYPE) {
         if (vtParent->pointer > vt->pointer)
             return true;
         if (vtParent->pointer < vt->pointer && vtParent->isIntegral())

```

</div></details>
<details><summary><strong>cppcheck_26</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|26|1|3|3|2|6|
<p><strong>At lib/tokenlist.cpp</strong></p>

```patch
@@ -728,7 +728,7 @@ static void compileBinOp(Token *&tok, AST_state& state, void (*f)(Token *&tok, A
     Token *binop = tok;
     if (f) {
         tok = tok->next();
-        if (Token::Match(binop, "::|. ~"))
+        if (Token::simpleMatch(binop, ":: ~"))
             tok = tok->next();
         state.depth++;
         if (tok && state.depth <= AST_MAX_DEPTH)
@@ -934,8 +934,8 @@ static void compilePrecedence2(Token *&tok, AST_state& state)
                 state.op.push(tok);
                 tok = tok->tokAt(3);
                 break;
-            }
-            compileBinOp(tok, state, compileScope);
+            } else
+                compileBinOp(tok, state, compileScope);
         } else if (tok->str() == "[") {
             if (state.cpp && isPrefixUnary(tok, state.cpp) && Token::Match(tok->link(), "] (|{")) { // Lambda
                 // What we do here:

```

</div></details>
<details><summary><strong>cppcheck_27</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|27|1|4|6|2|10|
<p><strong>At lib/valueflow.cpp</strong></p>

```patch
@@ -766,10 +766,12 @@ static void setTokenValue(Token* tok, const ValueFlow::Value &value, const Setti
              parent->astOperand1() &&
              parent->astOperand2()) {
-        const bool noninvertible = parent->isComparisonOp() || Token::Match(parent, "%|/|&|%or%");
+        // Dont compare impossible values
+        if (parent->isComparisonOp() && value.isImpossible())
+            return;
         // Skip operators with impossible values that are not invertible
-        if (noninvertible && value.isImpossible())
+        if (Token::Match(parent, "%|/|&|%or%") && value.isImpossible())
             return;
         // known result when a operand is 0.
@@ -791,15 +793,11 @@ static void setTokenValue(Token* tok, const ValueFlow::Value &value, const Setti
         }
         for (const ValueFlow::Value &value1 : parent->astOperand1()->values()) {
-            if (noninvertible && value1.isImpossible())
-                continue;
             if (!value1.isIntValue() && !value1.isFloatValue() && !value1.isTokValue())
                 continue;
             if (value1.isTokValue() && (!parent->isComparisonOp() || value1.tokvalue->tokType() != Token::eString))
                 continue;
             for (const ValueFlow::Value &value2 : parent->astOperand2()->values()) {
-                if (noninvertible && value2.isImpossible())
-                    continue;
                 if (!value2.isIntValue() && !value2.isFloatValue() && !value2.isTokValue())
                     continue;
                 if (value2.isTokValue() && (!parent->isComparisonOp() || value2.tokvalue->tokType() != Token::eString || value1.isTokValue()))

```

</div></details>
<details><summary><strong>cppcheck_28</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|28|1|0|2|1|2|
<p><strong>At lib/checkautovariables.cpp</strong></p>

```patch
@@ -593,8 +593,6 @@ void CheckAutoVariables::checkVarLifetimeScope(const Token * start, const Token
                             continue;
                         if (!isLifetimeBorrowed(tok, mSettings))
                             continue;
-                        if (tokvalue->exprId() == tok->exprId() && !(tok->variable() && tok->variable()->isArray()))
-                            continue;
                         if ((tokvalue->variable() && !isEscapedReference(tokvalue->variable()) &&
                              isInScope(tokvalue->variable()->nameToken(), scope)) ||
                             isDeadTemporary(mTokenizer->isCPP(), tokvalue, tok, &mSettings->library)) {

```

</div></details>
<details><summary><strong>cppcheck_29</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|29|1|0|2|1|2|
<p><strong>At lib/tokenize.cpp</strong></p>

```patch
@@ -10890,8 +10890,6 @@ void Tokenizer::simplifyOperatorName()
                 op += par->strAt(1);
                 par = par->tokAt(2);
                 done = true;
-            } else if (par->str() != "(") {
-                syntaxError(par);
             }
         }

```

</div></details>
<details><summary><strong>cppcheck_30</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|cppcheck|30|1|1|1|1|2|
<p><strong>At lib/astutils.cpp</strong></p>

```patch
@@ -1353,7 +1353,7 @@ bool isVariableChanged(const Token *tok, int indirect, const Settings *settings,
         }
     }
-    if (cpp && Token::simpleMatch(tok2->astParent(), ">>") && tok2->astParent()->astOperand2() == tok2 && isLikelyStreamRead(cpp, tok2->astParent()))
+    if (isLikelyStreamRead(cpp, tok->previous()))
         return true;
     if (isLikelyStream(cpp, tok2))

```

</div></details>
<details><summary><strong>dlt_daemon_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|dlt_daemon|1|1|1|1|1|2|
<p><strong>At src/shared/dlt_common.c</strong></p>

```patch
@@ -404,7 +404,7 @@ DltReturnValue dlt_filter_load(DltFilter *filter, const char *filename, int verb
     while (!feof(handle)) {
         str1[0] = 0;
-        if (fscanf(handle, "%254s", str1) != 1)
+        if (fscanf(handle, "%s", str1) != 1)
             break;
         if (str1[0] == 0)

```

</div></details>
<details><summary><strong>example_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|example|1|1|1|1|1|2|
<p><strong>At example.c</strong></p>

```patch
@@ -1,7 +1,7 @@
 int func1(int x) {
     int y = 100;
     y = x;
-    if (x > 100) {
+    if (x >= 100) {
         return -y;
     }
     return y;

```

</div></details>
<details><summary><strong>exiv2_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|1|1|2|1|1|3|
<p><strong>At src/jpgimage.cpp</strong></p>

```patch
@@ -637,8 +637,9 @@ namespace Exiv2 {
                 // Read size and signature
                 std::memset(buf.pData_, 0x0, buf.size_);
                 bufRead = io_->read(buf.pData_, bufMinSize);
-                if (io_->error() || bufRead != bufMinSize)
+                if (io_->error())
                     throw Error(kerFailedToReadImageData);
+                if (bufRead != bufMinSize) exit(1);
                 const uint16_t size = mHasLength[marker] ? getUShort(buf.pData_, bigEndian) : 0;
                 if (bPrint && mHasLength[marker])
                     out << Internal::stringFormat(" | %7d ", size);

```

</div></details>
<details><summary><strong>exiv2_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|2|1|4|6|1|10|
<p><strong>At src/crwimage_int.cpp</strong></p>

```patch
@@ -1254,12 +1254,10 @@ namespace Exiv2 {
         for (ExifData::const_iterator i = b; i != e; ++i) {
             if (i->ifdId() != ifdId) continue;
             const uint16_t s = i->tag()*2 + static_cast<uint16_t>(i->size());
-            if (s <= size) {
-                if (len < s) len = s;
-                i->copy(buf.pData_ + i->tag()*2, byteOrder);
-            } else {
-                EXV_ERROR << "packIfdId out-of-bounds error: s = " << std::dec << s << "\n";
-            }
+            assert(s <= size);
+            if (len < s) len = s;
+            i->copy(buf.pData_ + i->tag()*2, byteOrder);
+            
         }
         // Round the size to make it even.
         buf.size_ = len + len%2;

```

</div></details>
<details><summary><strong>exiv2_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|3|1|2|4|1|6|
<p><strong>At src/jp2image.cpp</strong></p>

```patch
@@ -656,14 +656,12 @@ static void boxes_check(size_t b,size_t m)
         char*         p      = (char*) boxBuf.pData_;
         bool          bWroteColor = false ;
-        while ( count < length && !bWroteColor ) {
+        while ( count < length || !bWroteColor ) {
             enforce(sizeof(Jp2BoxHeader) <= length - count, Exiv2::kerCorruptedMetadata);
             Jp2BoxHeader* pSubBox = (Jp2BoxHeader*) (p+count) ;
             // copy data.  pointer could be into a memory mapped file which we will decode!
-            // pSubBox isn't always an aligned pointer, so use memcpy to do the copy.
-            Jp2BoxHeader   subBox;
-            memcpy(&subBox, pSubBox, sizeof(Jp2BoxHeader));
+            Jp2BoxHeader   subBox = *pSubBox ;
             Jp2BoxHeader   newBox =  subBox;
             if ( count < length ) {

```

</div></details>
<details><summary><strong>exiv2_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|4|1|2|6|1|8|
<p><strong>At src/nikonmn_int.cpp</strong></p>

```patch
@@ -370,12 +370,8 @@ namespace Exiv2 {
                                                const ExifData*)
     {
         if (value.count() >= 1) {
-            const unsigned long focusArea = value.toLong(0);
-            if (focusArea >= EXV_COUNTOF(nikonFocusarea)) {
-                os << "Invalid value";
-            } else {
-                os << nikonFocusarea[focusArea];
-            }
+            unsigned long focusArea = value.toLong(0);
+            os << nikonFocusarea[focusArea];
         }
         if (value.count() >= 2) {
             os << "; ";

```

</div></details>
<details><summary><strong>exiv2_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|5|1|0|1|1|1|
<p><strong>At src/jp2image.cpp</strong></p>

```patch
@@ -908,7 +908,6 @@ static void boxes_check(size_t b,size_t m)
                 case kJp2BoxTypeUuid:
                 {
-                    enforce(boxBuf.size_ >= 24, Exiv2::kerCorruptedMetadata);
                     if(memcmp(boxBuf.pData_ + 8, kJp2UuidExif, 16) == 0)
                     {
 #ifdef EXIV2_DEBUG_MESSAGES

```

</div></details>
<details><summary><strong>exiv2_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|6|1|0|2|2|2|
<p><strong>At src/pngimage.cpp</strong></p>

```patch
@@ -33,7 +33,6 @@
 #include "image_int.hpp"
 #include "basicio.hpp"
 #include "error.hpp"
-#include "enforce.hpp"
 #include "futils.hpp"
 #include "types.hpp"
@@ -469,7 +468,6 @@ namespace Exiv2 {
                     }
                     profileName_ = std::string(reinterpret_cast<char *>(chunkData.pData_), iccOffset-1);
                     ++iccOffset; // +1 = 'compressed' flag
-                    enforce(iccOffset <= chunkLength, Exiv2::kerCorruptedMetadata);
                     zlibToDataBuf(chunkData.pData_ + iccOffset, chunkLength - iccOffset, iccProfile_);
 #ifdef DEBUG

```

</div></details>
<details><summary><strong>exiv2_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|7|1|2|6|2|8|
<p><strong>At src/crwimage_int.cpp</strong></p>

```patch
@@ -579,7 +579,7 @@ namespace Exiv2 {
     void CiffComponent::setValue(DataBuf buf)
     {
         if (isAllocated_) {
-            delete[] pData_;
+            delete pData_;
             pData_ = 0;
             size_ = 0;
         }
@@ -1187,11 +1187,7 @@ namespace Exiv2 {
                                                  pCrwMapping->crwDir_);
         if (edX != edEnd || edY != edEnd || edO != edEnd) {
             uint32_t size = 28;
-            if (cc) {
-              if (cc->size() < size)
-                throw Error(kerCorruptedMetadata);
-              size = cc->size();
-            }
+            if (cc && cc->size() > size) size = cc->size();
             DataBuf buf(size);
             std::memset(buf.pData_, 0x0, buf.size_);
             if (cc) std::memcpy(buf.pData_ + 8, cc->pData() + 8, cc->size() - 8);

```

</div></details>
<details><summary><strong>exiv2_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|8|1|5|3|1|8|
<p><strong>At src/pngimage.cpp</strong></p>

```patch
@@ -469,9 +469,11 @@ namespace Exiv2
                 } else if (chunkType == "iCCP") {
                     // The ICC profile name can vary from 1-79 characters.
                     uint32_t iccOffset = 0;
-                    do {
-                      enforce(iccOffset < 80 && iccOffset < chunkLength, Exiv2::kerCorruptedMetadata);
-                    } while(chunkData.pData_[iccOffset++] != 0x00);
+                    while (iccOffset < 80 && iccOffset < chunkLength) {
+                        if (chunkData.pData_[iccOffset++] == 0x00) {
+                            break;
+                        }
+                    }
                     profileName_ = std::string(reinterpret_cast<char *>(chunkData.pData_), iccOffset-1);
                     ++iccOffset; // +1 = 'compressed' flag

```

</div></details>
<details><summary><strong>exiv2_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|9|1|2|2|2|4|
<p><strong>At src/crwimage_int.cpp</strong></p>

```patch
@@ -281,7 +281,7 @@ namespace Exiv2 {
         if (size < 4)
             throw Error(kerCorruptedMetadata);
         uint32_t o = getULong(pData + size - 4, byteOrder);
-        if ( o > size-2 )
+        if ( o+2 > size )
             throw Error(kerCorruptedMetadata);
         uint16_t count = getUShort(pData + o, byteOrder);
 #ifdef DEBUG
@@ -289,7 +289,7 @@ namespace Exiv2 {
                   <<", " << count << " entries \n";
 #endif
         o += 2;
-        if ( static_cast<uint32_t>(count) * 10 > size-o )
+        if ( (o + (count * 10)) > size )
             throw Error(kerCorruptedMetadata);
         for (uint16_t i = 0; i < count; ++i) {

```

</div></details>
<details><summary><strong>exiv2_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|10|1|0|1|1|1|
<p><strong>At src/psdimage.cpp</strong></p>

```patch
@@ -199,7 +199,6 @@ namespace Exiv2 {
             throw Error(kerNotAnImage, "Photoshop");
         }
         uint32_t resourcesLength = getULong(buf, bigEndian);
-        enforce(resourcesLength < io_->size(), Exiv2::kerCorruptedMetadata);
         while (resourcesLength > 0)
         {

```

</div></details>
<details><summary><strong>exiv2_11</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|11|1|2|5|5|7|
<p><strong>At src/iptc.cpp</strong></p>

```patch
@@ -439,7 +439,6 @@ namespace Exiv2 {
         std::cerr << "IptcParser::decode, size = " << size << "\n";
 #endif
         const byte* pRead = pData;
-        const byte* const pEnd = pData + size;
         iptcData.clear();
         uint16_t record = 0;
@@ -447,7 +446,7 @@ namespace Exiv2 {
         uint32_t sizeData = 0;
         byte extTest = 0;
-        while (6 <= static_cast<size_t>(pEnd - pRead)) {
+        while (pRead + 3 < pData + size) {
             // First byte should be a marker. If it isn't, scan forward and skip
             // the chunk bytes present in some images. This deviates from the
             // standard, which advises to treat such cases as errors.
@@ -461,7 +460,6 @@ namespace Exiv2 {
                 uint16_t sizeOfSize = (getUShort(pRead, bigEndian) & 0x7FFF);
                 if (sizeOfSize > 4) return 5;
                 pRead += 2;
-                if (sizeOfSize > static_cast<size_t>(pEnd - pRead)) return 6;
                 sizeData = 0;
                 for (; sizeOfSize > 0; --sizeOfSize) {
                     sizeData |= *pRead++ << (8 *(sizeOfSize-1));
@@ -472,7 +470,7 @@ namespace Exiv2 {
                 sizeData = getUShort(pRead, bigEndian);
                 pRead += 2;
             }
-            if (sizeData <= static_cast<size_t>(pEnd - pRead)) {
+            if (pRead + sizeData <= pData + size) {
                 int rc = 0;
                 if ((rc = readData(iptcData, dataSet, record, pRead, sizeData)) != 0) {
 #ifndef SUPPRESS_WARNINGS
@@ -486,7 +484,6 @@ namespace Exiv2 {
             else {
                 EXV_WARNING << "IPTC dataset " << IptcKey(dataSet, record)
                             << " has invalid size " << sizeData << "; skipped.\n";
-                return 7;
             }
 #endif
             pRead += sizeData;

```

</div></details>
<details><summary><strong>exiv2_12</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|12|1|3|10|2|13|
<p><strong>At src/pngchunk_int.cpp</strong></p>

```patch
@@ -653,17 +653,9 @@ namespace Exiv2 {
             }
         }
-        // Parse the length.
-        long length = 0;
+        const char* startOfLength = sp;
         while ('0' <= *sp && *sp <= '9')
         {
-            // Compute the new length using unsigned long, so that we can
-            // check for overflow.
-            const unsigned long newlength = (10 * static_cast<unsigned long>(length)) + (*sp - '0');
-            if (newlength > static_cast<unsigned long>(std::numeric_limits<long>::max())) {
-                return DataBuf(); // Integer overflow.
-            }
-            length = static_cast<long>(newlength);
             sp++;
             if (sp == eot )
             {
@@ -675,7 +667,8 @@ namespace Exiv2 {
             return DataBuf();
         }
-        enforce(length <= (eot - sp)/2, Exiv2::kerCorruptedMetadata);
+        long length = (long) atol(startOfLength);
+        enforce(0 <= length && length <= (eot - sp)/2, Exiv2::kerCorruptedMetadata);
         // Allocate space
         if (length == 0)

```

</div></details>
<details><summary><strong>exiv2_13</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|13|1|1|1|1|2|
<p><strong>At src/jp2image.cpp</strong></p>

```patch
@@ -501,7 +501,7 @@ namespace Exiv2
                             subBox.length = getLong((byte*)&subBox.length, bigEndian);
                             subBox.type = getLong((byte*)&subBox.type, bigEndian);
-                            if (subBox.length < sizeof(box) || subBox.length > io_->size() - io_->tell()) {
+                            if (subBox.length > io_->size() - io_->tell()) {
                                 throw Error(kerCorruptedMetadata);
                             }

```

</div></details>
<details><summary><strong>exiv2_14</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|14|1|4|2|1|6|
<p><strong>At src/tiffimage_int.cpp</strong></p>

```patch
@@ -1695,8 +1695,10 @@ namespace Exiv2 {
             TiffFinder finder(0x00fe, imageGroups[i]);
             pSourceDir->accept(finder);
             TiffEntryBase* te = dynamic_cast<TiffEntryBase*>(finder.result());
-            const Value* pV = te != NULL ? te->pValue() : NULL;
-            if (pV && pV->typeId() == unsignedLong && pV->count() == 1 && (pV->toLong() & 1) == 0) {
+            if (   te
+                && te->pValue()->typeId() == unsignedLong
+                && te->pValue()->count() == 1
+                && (te->pValue()->toLong() & 1) == 0) {
                 primaryGroups.push_back(te->group());
             }
         }

```

</div></details>
<details><summary><strong>exiv2_15</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|15|1|1|1|1|2|
<p><strong>At src/easyaccess.cpp</strong></p>

```patch
@@ -175,7 +175,7 @@ namespace Exiv2 {
                     md = md_st;
                     break;
                 }
-                while (strcmp(sensKeys->keys[idx++], md_st->key().c_str()) != 0 && idx < sensKeys->count) {}
+                while (strcmp(sensKeys->keys[idx++], md_st->key().c_str()) != 0 && idx < cnt) {}
             }
             break;
         }

```

</div></details>
<details><summary><strong>exiv2_16</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|16|1|1|16|1|17|
<p><strong>At src/exif.cpp</strong></p>

```patch
@@ -229,22 +229,7 @@ namespace Exiv2 {
               fct = nullptr;
             }
         }
-        if ( fct ) {
-          // https://github.com/Exiv2/exiv2/issues/1706
-          // Sometimes the type of the value doesn't match what the
-          // print function expects. (The expected types are stored
-          // in the TagInfo tables, but they are not enforced when the
-          // metadata is parsed.) These type mismatches can sometimes
-          // cause a std::out_of_range exception to be thrown.
-          try {
-            fct(os, value(), pMetadata);
-          } catch (std::out_of_range&) {
-            os << "Bad value";
-#ifdef EXIV2_DEBUG_MESSAGES
-            std::cerr << "Caught std::out_of_range exception in Exifdatum::write().\n";
-#endif
-          }
-        }
+        if ( fct ) fct(os, value(), pMetadata);
         return os;
     }

```

</div></details>
<details><summary><strong>exiv2_17</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|17|1|4|10|3|14|
<p><strong>At src/value.cpp</strong></p>

```patch
@@ -913,10 +913,7 @@ namespace Exiv2 {
         std::memcpy(b, reinterpret_cast<const char*>(buf), 8);
         int scanned = sscanf(b, "%4d%2d%2d",
                              &date_.year, &date_.month, &date_.day);
-        if (   scanned != 3
-            || date_.year < 0
-            || date_.month < 1 || date_.month > 12
-            || date_.day < 1 || date_.day > 31) {
+        if (scanned != 3){
 #ifndef SUPPRESS_WARNINGS
             EXV_WARNING << Error(kerUnsupportedDateFormat) << "\n";
 #endif
@@ -934,12 +931,9 @@ namespace Exiv2 {
 #endif
             return 1;
         }
-        int scanned = sscanf(buf.c_str(), "%4d-%2d-%2d",
+        int scanned = sscanf(buf.c_str(), "%4d-%d-%d",
                              &date_.year, &date_.month, &date_.day);
-        if (   scanned != 3
-            || date_.year < 0
-            || date_.month < 1 || date_.month > 12
-            || date_.day < 1 || date_.day > 31) {
+        if (scanned != 3){
 #ifndef SUPPRESS_WARNINGS
             EXV_WARNING << Error(kerUnsupportedDateFormat) << "\n";
 #endif
@@ -960,7 +954,7 @@ namespace Exiv2 {
         // sprintf wants to add the null terminator, so use oversized buffer
         char temp[9];
-        int wrote = snprintf(temp, sizeof(temp), "%04d%02d%02d", date_.year, date_.month, date_.day);
+        int wrote = sprintf(temp, "%04d%02d%02d", date_.year, date_.month, date_.day);
         assert(wrote == 8);
         std::memcpy(buf, temp, wrote);
         return wrote;

```

</div></details>
<details><summary><strong>exiv2_18</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|18|1|1|6|1|7|
<p><strong>At src/tiffcomposite_int.cpp</strong></p>

```patch
@@ -1236,12 +1236,7 @@ namespace Exiv2 {
                                                   valueIdx,
                                                   dataIdx,
                                                   imageIdx);
-#ifndef SUPPRESS_WARNINGS
-            if (len > 4) {
-                EXV_ERROR << "Unexpected length in TiffDirectory::writeDirEntry(): len == "
-                          << len << ".\n";
-            }
-#endif
+            assert(len <= 4);
             if (len < 4) {
                 memset(buf, 0x0, 4);
                 ioWrapper.write(buf, 4 - len);

```

</div></details>
<details><summary><strong>exiv2_19</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|19|1|0|1|1|1|
<p><strong>At src/tiffvisitor_int.cpp</strong></p>

```patch
@@ -1599,7 +1599,6 @@ namespace Exiv2 {
             v->read(pData, size, byteOrder());
         } else {
             // Prevent large memory allocations: https://github.com/Exiv2/exiv2/issues/1881
-            enforce(isize <= 1024 * 1024, kerCorruptedMetadata);
             // #1143 Write a "hollow" buffer for the preview image
             //       Sadly: we don't know the exact location of the image in the source (it's near offset)

```

</div></details>
<details><summary><strong>exiv2_20</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|exiv2|20|1|1|1|1|2|
<p><strong>At src/exiv2.cpp</strong></p>

```patch
@@ -720,7 +720,7 @@ int Params::evalPrintFlags(const std::string& optArg)
                     printItems_ |= prHex;
                     break;
                 case 'V':
-                    printItems_ |= prSet | prKey | prType | prValue;
+                    printItems_ |= prSet | prValue;
                     break;
                 default:
                     std::cerr << progname() << ": " << _("Unrecognized print item") << " `" << i << "'\n";

```

</div></details>
<details><summary><strong>jerryscript_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|1|1|24|30|3|54|
<p><strong>At jerry-core/parser/js/js-scanner.c</strong></p>

```patch
@@ -3159,6 +3159,11 @@ scan_completed:
   }
   PARSER_CATCH
   {
+    if (context_p->error != PARSER_ERR_OUT_OF_MEMORY)
+    {
+      context_p->error = PARSER_ERR_NO_ERROR;
+    }
+
 #if ENABLED (JERRY_ES2015)
     while (scanner_context.active_binding_list_p != NULL)
     {
@@ -3166,41 +3171,28 @@ scan_completed:
     }
 #endif /* ENABLED (JERRY_ES2015) */
-    if (JERRY_UNLIKELY (context_p->error != PARSER_ERR_OUT_OF_MEMORY))
+    PARSER_TRY (context_p->try_buffer)
     {
-      /* Ignore the errors thrown by the lexer. */
-      context_p->error = PARSER_ERR_NO_ERROR;
-
-      /* The following code may allocate memory, so it is enclosed in a try/catch. */
-      PARSER_TRY (context_p->try_buffer)
+#if ENABLED (JERRY_ES2015)
+      if (scanner_context.status_flags & SCANNER_CONTEXT_THROW_ERR_ASYNC_FUNCTION)
       {
-  #if ENABLED (JERRY_ES2015)
-        if (scanner_context.status_flags & SCANNER_CONTEXT_THROW_ERR_ASYNC_FUNCTION)
-        {
-          JERRY_ASSERT (scanner_context.async_source_p != NULL);
+        JERRY_ASSERT (scanner_context.async_source_p != NULL);
-          scanner_info_t *info_p;
-          info_p = scanner_insert_info (context_p, scanner_context.async_source_p, sizeof (scanner_info_t));
-          info_p->type = SCANNER_TYPE_ERR_ASYNC_FUNCTION;
-        }
-  #endif /* ENABLED (JERRY_ES2015) */
-
-        while (scanner_context.active_literal_pool_p != NULL)
-        {
-          scanner_pop_literal_pool (context_p, &scanner_context);
-        }
+        scanner_info_t *info_p;
+        info_p = scanner_insert_info (context_p, scanner_context.async_source_p, sizeof (scanner_info_t));
+        info_p->type = SCANNER_TYPE_ERR_ASYNC_FUNCTION;
       }
-      PARSER_CATCH
+#endif /* ENABLED (JERRY_ES2015) */
+
+      while (scanner_context.active_literal_pool_p != NULL)
       {
-        JERRY_ASSERT (context_p->error == PARSER_ERR_OUT_OF_MEMORY);
+        scanner_pop_literal_pool (context_p, &scanner_context);
       }
-      PARSER_TRY_END
     }
-
-    JERRY_ASSERT (context_p->error == PARSER_ERR_NO_ERROR || context_p->error == PARSER_ERR_OUT_OF_MEMORY);
-
-    if (context_p->error == PARSER_ERR_OUT_OF_MEMORY)
+    PARSER_CATCH
     {
+      JERRY_ASSERT (context_p->error == PARSER_ERR_NO_ERROR);
+
       while (scanner_context.active_literal_pool_p != NULL)
       {
         scanner_literal_pool_t *literal_pool_p = scanner_context.active_literal_pool_p;
@@ -3210,10 +3202,12 @@ scan_completed:
         parser_list_free (&literal_pool_p->literal_pool);
         scanner_free (literal_pool_p, sizeof (scanner_literal_pool_t));
       }
-
-      parser_stack_free (context_p);
-      return;
     }
+    PARSER_TRY_END
+
+#if ENABLED (JERRY_ES2015)
+    context_p->status_flags &= (uint32_t) ~PARSER_IS_GENERATOR_FUNCTION;
+#endif /* ENABLED (JERRY_ES2015) */
   }
   PARSER_TRY_END

```

</div></details>
<details><summary><strong>jerryscript_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|2|1|0|1|1|1|
<p><strong>At jerry-core/vm/vm.c</strong></p>

```patch
@@ -4144,7 +4144,6 @@ vm_loop (vm_frame_ctx_t *frame_ctx_p) /**< frame context */
             if (ECMA_IS_VALUE_ERROR (result))
             {
-              stack_top_p[-3] = index;
               goto error;
             }

```

</div></details>
<details><summary><strong>jerryscript_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|3|1|1|1|1|2|
<p><strong>At jerry-core/ecma/operations/ecma-regexp-object.c</strong></p>

```patch
@@ -3494,7 +3494,7 @@ ecma_regexp_match_helper (ecma_value_t this_arg, /**< this argument */
       index = ecma_op_advance_string_index (str_p, index, full_unicode);
       last_index = ecma_make_length_value (index);
-      ecma_value_t next_set_status = ecma_op_object_put (obj_p, ecma_get_magic_string (LIT_MAGIC_STRING_LASTINDEX_UL), last_index, true);
+      ecma_value_t next_set_status = ecma_op_object_put (obj_p, ecma_get_magic_string (LIT_MAGIC_STRING_LASTINDEX_UL), ecma_make_length_value(index), true);
 #else /* !JERRY_ESNEXT */
       ecma_number_t index = ecma_get_number_from_value (last_index);
       ecma_free_value (last_index);

```

</div></details>
<details><summary><strong>jerryscript_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|4|1|0|7|1|7|
<p><strong>At jerry-core/ecma/builtin-objects/ecma-builtin-array-prototype.c</strong></p>

```patch
@@ -872,13 +872,6 @@ ecma_builtin_array_prototype_object_slice (ecma_value_t arg1, /**< start */
         return ecma_make_object_value (new_array_p);
       }
-      /* Source array's length could be changed during the start/end normalization.
-       * If the "end" value is greater than the current length, clamp the value to avoid buffer-overflow. */
-      if (ext_from_obj_p->u.array.length < end)
-      {
-        end = ext_from_obj_p->u.array.length;
-      }
-
       ecma_extended_object_t *ext_to_obj_p = (ecma_extended_object_t *) new_array_p;
 #if JERRY_ESNEXT

```

</div></details>
<details><summary><strong>jerryscript_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|5|1|5|8|1|13|
<p><strong>At jerry-core/parser/js/js-lexer.c</strong></p>

```patch
@@ -3273,17 +3273,14 @@ lexer_expect_object_literal_id (parser_context_t *context_p, /**< context */
 #endif /* JERRY_ESNEXT */
       case LIT_CHAR_LEFT_BRACE:
       {
-        const uint32_t static_block_flags =
-          (LEXER_OBJ_IDENT_CLASS_NO_STATIC | LEXER_OBJ_IDENT_CLASS_PRIVATE | LEXER_OBJ_IDENT_CLASS_IDENTIFIER);
-
-        if ((ident_opts & static_block_flags) == LEXER_OBJ_IDENT_CLASS_IDENTIFIER)
+        if (ident_opts & (LEXER_OBJ_IDENT_CLASS_NO_STATIC | LEXER_OBJ_IDENT_CLASS_PRIVATE))
         {
-          context_p->token.type = LEXER_LEFT_BRACE;
-          lexer_consume_next_character (context_p);
-          return;
+          break;
         }
-        break;
+        context_p->token.type = LEXER_LEFT_BRACE;
+        lexer_consume_next_character (context_p);
+        return;
       }
       case LIT_CHAR_RIGHT_BRACE:
       {

```

</div></details>
<details><summary><strong>jerryscript_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|6|1|0|2|1|2|
<p><strong>At jerry-core/ecma/operations/ecma-atomics-object.c</strong></p>

```patch
@@ -192,8 +192,6 @@ ecma_atomic_read_modify_write (ecma_value_t typedarray, /**< typedArray argument
   /* 9. */
   uint32_t indexed_position = ecma_number_to_uint32 (idx) * element_size + offset;
-  ecma_free_value (idx);
-
   JERRY_UNUSED (indexed_position);
   JERRY_UNUSED (element_type);
   JERRY_UNUSED (val);

```

</div></details>
<details><summary><strong>jerryscript_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|7|1|7|4|1|11|
<p><strong>At jerry-core/vm/opcodes.c</strong></p>

```patch
@@ -1959,11 +1959,14 @@ opfunc_form_super_reference (ecma_value_t **vm_stack_top_p, /**< current vm stac
                              ecma_value_t prop_name, /**< property name to resolve */
                              uint8_t opcode) /**< current cbc opcode */
 {
-  ecma_environment_record_t *environment_record_p = ecma_op_get_environment_record (frame_ctx_p->lex_env_p);
-
-  if (environment_record_p && !ecma_op_this_binding_is_initialized (environment_record_p))
+  if (CBC_FUNCTION_GET_TYPE (frame_ctx_p->shared_p->bytecode_header_p->status_flags) == CBC_FUNCTION_CONSTRUCTOR)
   {
-    return ecma_raise_reference_error (ECMA_ERR_CALL_SUPER_CONSTRUCTOR_DERIVED_CLASS_BEFORE_THIS);
+    ecma_environment_record_t *environment_record_p = ecma_op_get_environment_record (frame_ctx_p->lex_env_p);
+
+  if (!ecma_op_this_binding_is_initialized (environment_record_p))
+    {
+      return ecma_raise_reference_error (ECMA_ERR_CALL_SUPER_CONSTRUCTOR_DERIVED_CLASS_BEFORE_THIS);
+    }
   }
   ecma_value_t parent = ecma_op_resolve_super_base (frame_ctx_p->lex_env_p);

```

</div></details>
<details><summary><strong>jerryscript_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|8|1|17|32|1|49|
<p><strong>At jerry-core/vm/opcodes.c</strong></p>

```patch
@@ -1403,58 +1403,43 @@ opfunc_private_set (ecma_value_t base, /**< this object */
                     ecma_value_t property, /**< property name */
                     ecma_value_t value) /**< ecma value */
 {
-  ecma_value_t base_obj = ecma_op_to_object (base);
-
-  if (ECMA_IS_VALUE_ERROR (base_obj))
-  {
-    return base_obj;
-  }
-
-  ecma_object_t *obj_p = ecma_get_object_from_value (base_obj);
+  ecma_object_t *obj_p = ecma_get_object_from_value (base);
   ecma_string_t *prop_name_p = ecma_get_string_from_value (property);
   ecma_string_t *private_key_p = NULL;
   ecma_property_t *prop_p = opfunc_find_private_element (obj_p, prop_name_p, &private_key_p, true);
-  ecma_value_t result;
   if (prop_p == NULL)
   {
-    result = ecma_raise_type_error (ECMA_ERR_CANNOT_WRITE_PRIVATE_MEMBER_TO_AN_OBJECT_WHOSE_CLASS_DID_NOT_DECLARE_IT);
+    return ecma_raise_type_error(ECMA_ERR_CANNOT_WRITE_PRIVATE_MEMBER_TO_AN_OBJECT_WHOSE_CLASS_DID_NOT_DECLARE_IT);
   }
-  else if (*prop_p & ECMA_PROPERTY_FLAG_DATA)
+
+  if (*prop_p & ECMA_PROPERTY_FLAG_DATA)
   {
     JERRY_ASSERT (ecma_prop_name_is_symbol (private_key_p));
     if (private_key_p->u.hash & ECMA_SYMBOL_FLAG_PRIVATE_INSTANCE_METHOD)
     {
-      result = ecma_raise_type_error (ECMA_ERR_PRIVATE_METHOD_IS_NOT_WRITABLE);
-    }
-    else
-    {
-      ecma_value_assign_value (&ECMA_PROPERTY_VALUE_PTR (prop_p)->value, value);
-      result = ecma_copy_value (value);
+      return ecma_raise_type_error(ECMA_ERR_PRIVATE_METHOD_IS_NOT_WRITABLE);
     }
-  }
-  else
-  {
-    ecma_getter_setter_pointers_t *get_set_pair_p = ecma_get_named_accessor_property (ECMA_PROPERTY_VALUE_PTR (prop_p));
+    
-    if (get_set_pair_p->setter_cp == JMEM_CP_NULL)
-    {
-      result = ecma_raise_type_error (ECMA_ERR_PRIVATE_FIELD_WAS_DEFINED_WITHOUT_A_SETTER);
-    }
-    else
-    {
-      ecma_object_t *setter_p = ECMA_GET_NON_NULL_POINTER (ecma_object_t, get_set_pair_p->setter_cp);
+    ecma_value_assign_value (&ECMA_PROPERTY_VALUE_PTR (prop_p)->value, value);
+    return ecma_copy_value (value);
+  }
+  
+  ecma_getter_setter_pointers_t *get_set_pair_p = ecma_get_named_accessor_property(ECMA_PROPERTY_VALUE_PTR(prop_p));
+   if(get_set_pair_p->setter_cp == JMEM_CP_NULL){
+     return ecma_raise_type_error(ECMA_ERR_PRIVATE_FIELD_WAS_DEFINED_WITHOUT_A_SETTER);
-      result = ecma_op_function_call (setter_p, base, &value, 1);
-    }
+    
   }
-  ecma_deref_object (obj_p);
+  ecma_object_t* setter_p = ECMA_GET_NON_NULL_POINTER(ecma_object_t,get_set_pair_p->setter_cp);
-  return result;
+
+  return ecma_op_function_call(setter_p,base,&value,1);
 } /* opfunc_private_set */
 /**

```

</div></details>
<details><summary><strong>jerryscript_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|9|1|0|2|1|2|
<p><strong>At jerry-core/ecma/operations/ecma-function-object.c</strong></p>

```patch
@@ -1769,8 +1769,6 @@ ecma_op_function_construct (ecma_object_t *func_obj_p, /**< Function object */
 {
   JERRY_ASSERT (func_obj_p != NULL && !ecma_is_lexical_environment (func_obj_p));
-  ECMA_CHECK_STACK_USAGE ();
-
   switch (ecma_get_object_type (func_obj_p))
   {
     case ECMA_OBJECT_TYPE_FUNCTION:

```

</div></details>
<details><summary><strong>jerryscript_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|10|1|0|4|2|4|
<p><strong>At jerry-core/ecma/builtin-objects/ecma-builtin-array-prototype.c</strong></p>

```patch
@@ -27,8 +27,6 @@
 #include "ecma-helpers.h"
 #include "ecma-objects.h"
 #include "ecma-string-object.h"
-
-#include "jcontext.h"
 #include "jrt.h"
 #include "lit-char-helpers.h"
@@ -2660,8 +2658,6 @@ ecma_builtin_array_flatten_into_array (ecma_value_t target, /**< target will con
                                        ecma_value_t mapped_value, /**< mapped value  */
                                        ecma_value_t thisArg) /**< this arg */
 {
-  ECMA_CHECK_STACK_USAGE ();
-
   /* 7. */
   ecma_length_t target_index = start;

```

</div></details>
<details><summary><strong>jerryscript_11</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|jerryscript|11|1|3|6|1|9|
<p><strong>At jerry-core/ecma/operations/ecma-container-object.c</strong></p>

```patch
@@ -64,14 +64,11 @@ ecma_op_internal_buffer_append (ecma_collection_t *container_p, /**< internal co
 {
   JERRY_ASSERT (container_p != NULL);
+  ecma_collection_push_back (container_p, ecma_copy_value_if_not_object (key_arg));
+
   if (lit_id == LIT_MAGIC_STRING_WEAKMAP_UL || lit_id == LIT_MAGIC_STRING_MAP_UL)
   {
-    ecma_value_t values[] = { ecma_copy_value_if_not_object (key_arg), ecma_copy_value_if_not_object (value_arg) };
-    ecma_collection_append (container_p, values, 2);
-  }
-  else
-  {
-    ecma_collection_push_back (container_p, ecma_copy_value_if_not_object (key_arg));
+    ecma_collection_push_back (container_p, ecma_copy_value_if_not_object (value_arg));
   }
   ECMA_CONTAINER_SET_SIZE (container_p, ECMA_CONTAINER_GET_SIZE (container_p) + 1);

```

</div></details>
<details><summary><strong>libchewing_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|1|1|2|1|1|3|
<p><strong>At src/chewingio.c</strong></p>

```patch
@@ -694,7 +694,8 @@ CHEWING_API void chewing_set_ChiEngMode(ChewingContext *ctx, int mode)
     if (mode == CHINESE_MODE || mode == SYMBOL_MODE) {
         // remove all data inside buffer as switching mode.
-        chewing_clean_bopomofo_buf(ctx);
+        BopomofoRemoveAll(&(ctx->data->bopomofoData));
+        MakeOutputWithRtn(ctx->output, ctx->data, KEYSTROKE_ABSORB);
         ctx->data->bChiSym = mode;
     }
 }

```

</div></details>
<details><summary><strong>libchewing_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|2|1|2|1|1|3|
<p><strong>At src/chewingio.c</strong></p>

```patch
@@ -694,7 +694,8 @@ CHEWING_API void chewing_set_ChiEngMode(ChewingContext *ctx, int mode)
     if (mode == CHINESE_MODE || mode == SYMBOL_MODE) {
         // remove all data inside buffer as switching mode.
-        chewing_clean_bopomofo_buf(ctx);
+        BopomofoRemoveAll(&(ctx->data->bopomofoData));
+        MakeOutputWithRtn(ctx->output, ctx->data, KEYSTROKE_ABSORB);
         ctx->data->bChiSym = mode;
     }
 }

```

</div></details>
<details><summary><strong>libchewing_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|3|1|3|3|2|6|
<p><strong>At src/chewingutil.c</strong></p>

```patch
@@ -591,8 +591,8 @@ void AutoLearnPhrase( ChewingData *pgdata )
 {
 	uint16_t bufPhoneSeq[ MAX_PHONE_SEQ_LEN + 1 ];
 	char bufWordSeq[ MAX_PHONE_SEQ_LEN * MAX_UTF8_SIZE + 1 ] = { 0 };
-	char *pos;
 	int i, from, len;
+	int bufWordLen;
 	int prev_pos = 0;
 	int pending = 0;
@@ -603,9 +603,9 @@ void AutoLearnPhrase( ChewingData *pgdata )
 			memcpy( bufPhoneSeq + prev_pos, &pgdata->phoneSeq[ from ], sizeof( uint16_t ) * len );
 			bufPhoneSeq[ prev_pos + len ] = (uint16_t) 0;
-			pos = ueStrSeek( bufWordSeq, prev_pos );
+			bufWordLen = strlen( bufWordSeq );
 			copyStringFromPreeditBuf( pgdata, from, len,
-				pos, bufWordSeq + sizeof( bufWordSeq ) - pos );
+				bufWordSeq + bufWordLen, sizeof( bufWordSeq ) - bufWordLen );
 			prev_pos += len;
 			pending = 1;
 		}

```

</div></details>
<details><summary><strong>libchewing_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|4|1|4|2|1|6|
<p><strong>At src/chewingio.c</strong></p>

```patch
@@ -1089,8 +1089,10 @@ CHEWING_API int chewing_handle_Up( ChewingContext *ctx )
 		key_buf_cursor--;
 	/* close candidate list, compared to Down key to open candidate list. */
-	if ( pgdata->bSelect ) {
-		ChoiceEndChoice( pgdata );
+	if ( ! pgdata->symbolKeyBuf[ key_buf_cursor ] ) {
+		if ( pgdata->bSelect ) {
+			ChoiceEndChoice( pgdata );
+		}
 	}
 	MakeOutputWithRtn( pgo, pgdata, keystrokeRtn );

```

</div></details>
<details><summary><strong>libchewing_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|5|1|0|3|1|3|
<p><strong>At src/chewingio.c</strong></p>

```patch
@@ -1727,9 +1727,6 @@ CHEWING_API int chewing_handle_ShiftSpace(ChewingContext *ctx)
     if (!pgdata->bSelect) {
         CheckAndResetRange(pgdata);
     }
-
-    chewing_set_ShapeMode(ctx, 1 - chewing_get_ShapeMode(ctx));
-
     CallPhrasing(pgdata, 0);
     MakeOutputWithRtn(pgo, pgdata, keystrokeRtn);
     return 0;

```

</div></details>
<details><summary><strong>libchewing_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|6|1|1|1|1|2|
<p><strong>At src/chewingutil.c</strong></p>

```patch
@@ -542,7 +542,7 @@ int ReleaseChiSymbolBuf( ChewingData *pgdata, ChewingOutput *pgo )
 	throwEnd = CountReleaseNum( pgdata );
-	pgo->nCommitStr += throwEnd;
+	pgo->nCommitStr = throwEnd;
 	if ( throwEnd ) {
 		/*
 		 * count how many chinese words in "chiSymbolBuf[ 0 .. (throwEnd - 1)]"

```

</div></details>
<details><summary><strong>libchewing_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|7|1|1|1|1|2|
<p><strong>At src/chewingutil.c</strong></p>

```patch
@@ -729,7 +729,7 @@ int CallPhrasing(ChewingData *pgdata, int all_phrasing)
             ch_count++;
         else {
             pgdata->bArrBrkpt[ch_count] = 1;
-            pgdata->bSymbolArrBrkpt[i] = 1;
+            pgdata->bSymbolArrBrkpt[ch_count] = 1;
         }
     }

```

</div></details>
<details><summary><strong>libchewing_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libchewing|8|1|1|1|1|2|
<p><strong>At src/chewingio.c</strong></p>

```patch
@@ -1383,7 +1383,7 @@ CHEWING_API int chewing_handle_Numlock( ChewingContext *ctx, int key )
 		 * and submit the words.
 		 */
 		int num = -1;
-		if ( key > '0' && key <= '9' )
+		if ( key > '0' && key < '9' )
 			num = key - '1';
 		else if ( key == '0' )
 			num = 9;

```

</div></details>
<details><summary><strong>libssh_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libssh|1|1|4|4|2|8|
<p><strong>At src/pki.c</strong></p>

```patch
@@ -724,7 +724,7 @@ int ssh_pki_import_privkey_base64(const char *b64_key,
                                   ssh_key *pkey)
 {
     ssh_key key;
-    char *openssh_header = NULL;
+    int cmp;
     if (b64_key == NULL || pkey == NULL) {
         return SSH_ERROR;
@@ -739,9 +739,9 @@ int ssh_pki_import_privkey_base64(const char *b64_key,
             passphrase ? "true" : "false");
     /* Test for OpenSSH key format first */
-    openssh_header = strstr(b64_key, OPENSSH_HEADER_BEGIN);
-    if (openssh_header != NULL) {
-        key = ssh_pki_openssh_privkey_import(openssh_header,
+    cmp = strncmp(b64_key, OPENSSH_HEADER_BEGIN, strlen(OPENSSH_HEADER_BEGIN));
+    if (cmp == 0) {
+        key = ssh_pki_openssh_privkey_import(b64_key,
                                              passphrase,
                                              auth_fn,
                                              auth_data);

```

</div></details>
<details><summary><strong>libtiff_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff|1|1|1|1|1|2|
<p><strong>At tools/tiffcrop.c</strong></p>

```patch
@@ -989,7 +989,7 @@ static int  readSeparateTilesIntoBuffer (TIFF* in, uint8 *obuf,
     nrow = (row + tl > imagelength) ? imagelength - row : tl;
     for (col = 0; col < imagewidth; col += tw)
       {
-      for (s = 0; s < spp && s < MAX_SAMPLES; s++)
+      for (s = 0; s < spp; s++)
         {  /* Read each plane of a tile set into srcbuffs[s] */
 	tbytes = TIFFReadTile(in, srcbuffs[s], col, row, 0, s);
         if (tbytes < 0  && !ignore)

```

</div></details>
<details><summary><strong>libtiff_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff|2|1|1|1|1|2|
<p><strong>At tools/gif2tiff.c</strong></p>

```patch
@@ -370,7 +370,7 @@ readextension(void)
     int status = 1;
     (void) getc(infile);
-    while ((count = getc(infile)) && count >= 0 && count <= 255)
+    while ((count = getc(infile)) && count <= 255)
         if (fread(buf, 1, count, infile) != (size_t) count) {
             fprintf(stderr, "short read from file %s (%s)\n",
                     filename, strerror(errno));

```

</div></details>
<details><summary><strong>libtiff_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff|3|1|0|2|1|2|
<p><strong>At tools/rgb2ycbcr.c</strong></p>

```patch
@@ -116,8 +116,6 @@ main(int argc, char* argv[])
 			break;
 		case 'h':
 			horizSubSampling = atoi(optarg);
-            if( horizSubSampling != 1 && horizSubSampling != 2 && horizSubSampling != 4 )
-                usage(-1);
 			break;
 		case 'v':
 			vertSubSampling = atoi(optarg);

```

</div></details>
<details><summary><strong>libtiff_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff|4|1|0|7|1|7|
<p><strong>At libtiff/tif_jpeg.c</strong></p>

```patch
@@ -1626,13 +1626,6 @@ JPEGSetupEncode(TIFF* tif)
 	case PHOTOMETRIC_YCBCR:
 		sp->h_sampling = td->td_ycbcrsubsampling[0];
 		sp->v_sampling = td->td_ycbcrsubsampling[1];
-                if( sp->h_sampling == 0 || sp->v_sampling == 0 )
-                {
-                    TIFFErrorExt(tif->tif_clientdata, module,
-                            "Invalig horizontal/vertical sampling value");
-                    return (0);
-                }
-
 		/*
 		 * A ReferenceBlackWhite field *must* be present since the
 		 * default value is inappropriate for YCbCr.  Fill in the

```

</div></details>
<details><summary><strong>libtiff_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff|5|1|0|9|1|9|
<p><strong>At libtiff/tif_strip.c</strong></p>

```patch
@@ -63,15 +63,6 @@ TIFFNumberOfStrips(TIFF* tif)
 	TIFFDirectory *td = &tif->tif_dir;
 	uint32 nstrips;
-    /* If the value was already computed and store in td_nstrips, then return it,
-       since ChopUpSingleUncompressedStrip might have altered and resized the
-       since the td_stripbytecount and td_stripoffset arrays to the new value
-       after the initial affectation of td_nstrips = TIFFNumberOfStrips() in
-       tif_dirread.c ~line 3612.
-       See http://bugzilla.maptools.org/show_bug.cgi?id=2587 */
-    if( td->td_nstrips )
-        return td->td_nstrips;
-
 	nstrips = (td->td_rowsperstrip == (uint32) -1 ? 1 :
 	     TIFFhowmany_32(td->td_imagelength, td->td_rowsperstrip));
 	if (td->td_planarconfig == PLANARCONFIG_SEPARATE)

```

</div></details>
<details><summary><strong>libtiff_sanitizer_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff_sanitizer|1|1|0|5|1|5|
<p><strong>At tools/tiff2ps.c</strong></p>

```patch
@@ -2466,11 +2466,6 @@ PSDataColorContig(FILE* fd, TIFF* tif, uint32 w, uint32 h, int nc)
 	unsigned char *cp, c;
 	(void) w;
-        if( es <= 0 )
-        {
-            TIFFError(filename, "Inconsistent value of es: %d", es);
-            return;
-        }
 	tf_buf = (unsigned char *) _TIFFmalloc(tf_bytesperrow);
 	if (tf_buf == NULL) {
 		TIFFError(filename, "No space for scanline buffer");

```

</div></details>
<details><summary><strong>libtiff_sanitizer_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff_sanitizer|2|1|1|1|1|2|
<p><strong>At tools/tiff2pdf.c</strong></p>

```patch
@@ -2923,7 +2923,7 @@ tsize_t t2p_readwrite_pdf_image_tile(T2P* t2p, TIFF* input, TIFF* output, ttile_
 				return(0);
 			}
 			if(TIFFGetField(input, TIFFTAG_JPEGTABLES, &count, &jpt) != 0) {
-				if (count > 4) {
+				if (count >= 4) {
                                         int retTIFFReadRawTile;
                     /* Ignore EOI marker of JpegTables */
 					_TIFFmemcpy(buffer, jpt, count - 2);

```

</div></details>
<details><summary><strong>libtiff_sanitizer_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff_sanitizer|3|1|0|7|1|7|
<p><strong>At libtiff/tif_jpeg.c</strong></p>

```patch
@@ -1632,13 +1632,6 @@ JPEGSetupEncode(TIFF* tif)
                             "Invalig horizontal/vertical sampling value");
                     return (0);
                 }
-                if( td->td_bitspersample > 16 )
-                {
-                    TIFFErrorExt(tif->tif_clientdata, module,
-                                 "BitsPerSample %d not allowed for JPEG",
-                                 td->td_bitspersample);
-                    return (0);
-                }
 		/*
 		 * A ReferenceBlackWhite field *must* be present since the

```

</div></details>
<details><summary><strong>libtiff_sanitizer_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libtiff_sanitizer|4|1|0|8|3|8|
<p><strong>At libtiff/tif_ojpeg.c</strong></p>

```patch
@@ -244,7 +244,6 @@ typedef enum {
 typedef struct {
 	TIFF* tif;
-        int decoder_ok;
 	#ifndef LIBJPEG_ENCAP_EXTERNAL
 	JMP_BUF exit_jmpbuf;
 	#endif
@@ -723,7 +722,6 @@ OJPEGPreDecode(TIFF* tif, uint16 s)
 		}
 		sp->write_curstrile++;
 	}
-	sp->decoder_ok = 1;
 	return(1);
 }
@@ -786,14 +784,8 @@ OJPEGPreDecodeSkipScanlines(TIFF* tif)
 static int
 OJPEGDecode(TIFF* tif, uint8* buf, tmsize_t cc, uint16 s)
 {
-        static const char module[]="OJPEGDecode";
 	OJPEGState* sp=(OJPEGState*)tif->tif_data;
 	(void)s;
-        if( !sp->decoder_ok )
-        {
-            TIFFErrorExt(tif->tif_clientdata,module,"Cannot decode: decoder not correctly initialized");
-            return 0;
-        }
 	if (sp->libjpeg_jpeg_query_style==0)
 	{
 		if (OJPEGDecodeRaw(tif,buf,cc)==0)

```

</div></details>
<details><summary><strong>libucl_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|1|1|6|5|2|11|
<p><strong>At src/ucl_emitter.c</strong></p>

```patch
@@ -509,9 +509,9 @@ ucl_emit_msgpack_elt (struct ucl_emitter_context *ctx,
 	case UCL_OBJECT:
 		ucl_emitter_print_key_msgpack (print_key, ctx, obj);
 		ucl_emit_msgpack_start_obj (ctx, obj, print_key);
-		it = NULL;
+		it = ucl_object_iterate_new (obj);
-		while ((cur = ucl_iterate_object (obj, &it, true)) != NULL) {
+		while ((cur = ucl_object_iterate_safe (it, true)) != NULL) {
 			LL_FOREACH (cur, celt) {
 				ucl_emit_msgpack_elt (ctx, celt, false, true);
 				/* XXX:
@@ -519,21 +519,22 @@ ucl_emit_msgpack_elt (struct ucl_emitter_context *ctx,
 				 * so in case of multi-value keys we are using merely the first
 				 * element ignoring others
 				 */
-				break;
 			}
 		}
+		ucl_object_iterate_free (it);
 		break;
 	case UCL_ARRAY:
 		ucl_emitter_print_key_msgpack (print_key, ctx, obj);
 		ucl_emit_msgpack_start_array (ctx, obj, print_key);
-		it = NULL;
+		it = ucl_object_iterate_new (obj);
-		while ((cur = ucl_iterate_object (obj, &it, true)) != NULL) {
+		while ((cur = ucl_object_iterate_safe (it, true)) != NULL) {
 			ucl_emit_msgpack_elt (ctx, cur, false, false);
 		}
+		ucl_object_iterate_free (it);
 		break;
 	case UCL_USERDATA:

```

</div></details>
<details><summary><strong>libucl_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|2|1|0|1|1|1|
<p><strong>At src/ucl_parser.c</strong></p>

```patch
@@ -1831,7 +1831,6 @@ ucl_parse_macro_arguments (struct ucl_parser *parser,
 			if (chunk->remain == 0) {
 				goto restore_chunk;
 			}
-			args_len ++;
 			ucl_chunk_skipc (chunk, p);
 			break;
 		case 99:

```

</div></details>
<details><summary><strong>libucl_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|3|1|0|1|1|1|
<p><strong>At src/ucl_parser.c</strong></p>

```patch
@@ -1016,7 +1016,6 @@ ucl_parse_key (struct ucl_parser *parser, struct ucl_chunk *chunk, bool *next_ke
 		ucl_chunk_skipc (chunk, p);
 		parser->prev_state = parser->state;
 		parser->state = UCL_STATE_MACRO_NAME;
-		*end_of_object = false;
 		return true;
 	}
 	while (p < chunk->end) {

```

</div></details>
<details><summary><strong>libucl_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|4|1|0|4|1|4|
<p><strong>At src/ucl_parser.c</strong></p>

```patch
@@ -1662,10 +1662,6 @@ ucl_state_machine (struct ucl_parser *parser)
 			}
 			else {
 				/* Skip any spaces */
-				while (p < chunk->end && ucl_test_character (*p,
-						UCL_CHARACTER_WHITESPACE_UNSAFE)) {
-					ucl_chunk_skipc (chunk, p);
-				}
 				p = chunk->pos;
 				if (*p == '[') {
 					parser->state = UCL_STATE_VALUE;

```

</div></details>
<details><summary><strong>libucl_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|5|1|0|1|1|1|
<p><strong>At src/ucl_parser.c</strong></p>

```patch
@@ -1016,7 +1016,6 @@ ucl_parse_key (struct ucl_parser *parser, struct ucl_chunk *chunk, bool *next_ke
 		ucl_chunk_skipc (chunk, p);
 		parser->prev_state = parser->state;
 		parser->state = UCL_STATE_MACRO_NAME;
-		*end_of_object = false;
 		return true;
 	}
 	while (p < chunk->end) {

```

</div></details>
<details><summary><strong>libucl_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libucl|6|1|0|4|1|4|
<p><strong>At src/ucl_parser.c</strong></p>

```patch
@@ -1662,10 +1662,6 @@ ucl_state_machine (struct ucl_parser *parser)
 			}
 			else {
 				/* Skip any spaces */
-				while (p < chunk->end && ucl_test_character (*p,
-						UCL_CHARACTER_WHITESPACE_UNSAFE)) {
-					ucl_chunk_skipc (chunk, p);
-				}
 				p = chunk->pos;
 				if (*p == '[') {
 					parser->state = UCL_STATE_VALUE;

```

</div></details>
<details><summary><strong>libxml2_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|1|1|2|6|2|8|
<p><strong>At parser.c</strong></p>

```patch
@@ -9825,7 +9825,6 @@ static void
 xmlParseEndTag2(xmlParserCtxtPtr ctxt, const xmlChar *prefix,
                 const xmlChar *URI, int line, int nsNr, int tlen) {
     const xmlChar *name;
-    size_t curLength;
     GROW;
     if ((RAW != '<') || (NXT(1) != '/')) {
@@ -9834,11 +9833,8 @@ xmlParseEndTag2(xmlParserCtxtPtr ctxt, const xmlChar *prefix,
     }
     SKIP(2);
-    curLength = ctxt->input->end - ctxt->input->cur;
-    if ((tlen > 0) && (curLength >= (size_t)tlen) &&
-        (xmlStrncmp(ctxt->input->cur, ctxt->name, tlen) == 0)) {
-        if ((curLength >= (size_t)(tlen + 1)) &&
-	    (ctxt->input->cur[tlen] == '>')) {
+    if ((tlen > 0) && (xmlStrncmp(ctxt->input->cur, ctxt->name, tlen) == 0)) {
+             if (ctxt->input->cur[tlen] == '>') {
 	    ctxt->input->cur += tlen + 1;
 	    ctxt->input->col += tlen + 1;
 	    goto done;

```

</div></details>
<details><summary><strong>libxml2_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|2|1|0|8|2|8|
<p><strong>At HTMLparser.c</strong></p>

```patch
@@ -2471,10 +2471,6 @@ htmlParseName(htmlParserCtxtPtr ctxt) {
 	       (*in == '_') || (*in == '-') ||
 	       (*in == ':') || (*in == '.'))
 	    in++;
-
-	if (in == ctxt->input->end)
-	    return(NULL);
-
 	if ((*in > 0) && (*in < 0x80)) {
 	    count = in - ctxt->input->cur;
 	    ret = xmlDictLookup(ctxt->dict, ctxt->input->cur, count);
@@ -2518,10 +2514,6 @@ htmlParseNameComplex(xmlParserCtxtPtr ctxt) {
 	NEXTL(l);
 	c = CUR_CHAR(l);
     }
-
-    if (ctxt->input->base > ctxt->input->cur - len)
-	return(NULL);
-
     return(xmlDictLookup(ctxt->dict, ctxt->input->cur - len, len));
 }

```

</div></details>
<details><summary><strong>libxml2_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|3|1|0|1|1|1|
<p><strong>At parser.c</strong></p>

```patch
@@ -6708,7 +6708,6 @@ xmlParseElementDecl(xmlParserCtxtPtr ctxt) {
 	if (!IS_BLANK_CH(CUR)) {
 	    xmlFatalErrMsg(ctxt, XML_ERR_SPACE_REQUIRED,
 		           "Space required after 'ELEMENT'\n");
-	    return(-1);
 	}
         SKIP_BLANKS;
         name = xmlParseName(ctxt);

```

</div></details>
<details><summary><strong>libxml2_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|4|1|1|3|1|4|
<p><strong>At parser.c</strong></p>

```patch
@@ -6933,9 +6933,7 @@ xmlParseReference(xmlParserCtxtPtr ctxt) {
      * far more secure as the parser will only process data coming from
      * the document entity by default.
      */
-    if ((ent->checked == 0) &&
-        ((ent->etype != XML_EXTERNAL_GENERAL_PARSED_ENTITY) ||
-         (ctxt->options & (XML_PARSE_NOENT | XML_PARSE_DTDVALID)))) {
+    if (ent->checked == 0) {
 	unsigned long oldnbent = ctxt->nbentities;
 	/*

```

</div></details>
<details><summary><strong>libxml2_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|5|1|15|3|3|18|
<p><strong>At parser.c</strong></p>

```patch
@@ -3353,7 +3353,11 @@ xmlParseNameComplex(xmlParserCtxtPtr ctxt) {
 	    return(NULL);
 	}
 	len += l;
-	NEXTL(l);
+	if (*(ctxt->input->cur) == '\n') {
+	ctxt->input->line++; ctxt->input->col = 1;
+    } else ctxt->input->col++;
+    ctxt->input->cur += l;
+	if (*ctxt->input->cur == '%') xmlParserHandlePEReference(ctxt);
 	c = CUR_CHAR(l);
 	while ((c != ' ') && (c != '>') && (c != '/') && /* accelerators */
 	       (((c >= 'a') && (c <= 'z')) ||
@@ -3930,7 +3934,11 @@ xmlParseEntityValue(xmlParserCtxtPtr ctxt, xmlChar **orig) {
 	    buf = tmp;
 	}
 	COPY_BUF(l,buf,len,c);
-	NEXTL(l);
+	if (*(ctxt->input->cur) == '\n') {
+	ctxt->input->line++; ctxt->input->col = 1;
+    } else ctxt->input->col++;
+    ctxt->input->cur += l;
+	if (*ctxt->input->cur == '%') xmlParserHandlePEReference(ctxt);
 	/*
 	 * Pop-up of finished entities.
 	 */
@@ -4365,7 +4373,11 @@ xmlParseSystemLiteral(xmlParserCtxtPtr ctxt) {
             }
 	}
 	COPY_BUF(l,buf,len,cur);
-	NEXTL(l);
+	if (*(ctxt->input->cur) == '\n') {
+	ctxt->input->line++; ctxt->input->col = 1;
+    } else ctxt->input->col++;
+    ctxt->input->cur += l;
+	if (*ctxt->input->cur == '%') xmlParserHandlePEReference(ctxt);
 	cur = CUR_CHAR(l);
 	if (cur == 0) {
 	    GROW;

```

</div></details>
<details><summary><strong>libxml2_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|6|1|0|1|1|1|
<p><strong>At parser.c</strong></p>

```patch
@@ -2252,7 +2252,6 @@ xmlPushInput(xmlParserCtxtPtr ctxt, xmlParserInputPtr input) {
     }
     if (((ctxt->inputNr > 40) && ((ctxt->options & XML_PARSE_HUGE) == 0)) ||
         (ctxt->inputNr > 1024)) {
-        xmlFatalErr(ctxt, XML_ERR_ENTITY_LOOP, NULL);
         while (ctxt->inputNr > 1)
             xmlFreeInputStream(inputPop(ctxt));
 	return(-1);

```

</div></details>
<details><summary><strong>libxml2_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|libxml2|7|1|0|1|1|1|
<p><strong>At parser.c</strong></p>

```patch
@@ -8468,7 +8468,6 @@ xmlParseInternalSubset(xmlParserCtxtPtr ctxt) {
      */
     if (RAW != '>') {
 	xmlFatalErr(ctxt, XML_ERR_DOCTYPE_NOT_FINISHED, NULL);
-	return;
     }
     NEXT;
 }

```

</div></details>
<details><summary><strong>md4c_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|1|1|1|2|1|3|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5641,8 +5641,7 @@ redo:
     }
     /* Check whether we are table continuation. */
-    if(pivot_line->type == MD_LINE_TABLE  &&  md_is_table_row(ctx, off, &off)  &&
-       n_parents == ctx->n_containers)
+    if(pivot_line->type == MD_LINE_TABLE  &&  md_is_table_row(ctx, off, &off))
     {
         line->type = MD_LINE_TABLE;
         goto done;

```

</div></details>
<details><summary><strong>md4c_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|2|1|0|4|1|4|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3961,10 +3961,6 @@ md_process_inlines(MD_CTX* ctx, const MD_LINE* lines, int n_lines)
                                 md_mark_get_ptr(ctx, title_mark - ctx->marks), title_mark->prev));
                     /* link/image closer may span multiple lines. */
-                    if(mark->ch == ']') {
-                        while(mark->end > line->end)
-                            line++;
-                    }
                     break;
                 }

```

</div></details>
<details><summary><strong>md4c_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|3|1|1|1|1|2|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3490,7 +3490,7 @@ static int
 md_split_simple_pairing_mark(MD_CTX* ctx, int mark_index, SZ n)
 {
     MD_MARK* mark = &ctx->marks[mark_index];
-    int new_mark_index = mark_index + (mark->end - mark->beg - n);
+    int new_mark_index = mark_index + (mark->end - mark->beg - 1);
     MD_MARK* dummy = &ctx->marks[new_mark_index];
     MD_ASSERT(mark->end - mark->beg > n);

```

</div></details>
<details><summary><strong>md4c_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|4|1|5|2|2|7|
<p><strong>At src/md4c.c</strong></p>

```patch
@@ -1589,6 +1589,8 @@ md_link_label_cmp(const CHAR* a_label, SZ a_size, const CHAR* b_label, SZ b_size
 {
     OFF a_off;
     OFF b_off;
+    int a_reached_end = FALSE;
+    int b_reached_end = FALSE;
     MD_UNICODE_FOLD_INFO a_fi = { { 0 }, 0 };
     MD_UNICODE_FOLD_INFO b_fi = { { 0 }, 0 };
     OFF a_fi_off = 0;
@@ -1597,17 +1599,18 @@ md_link_label_cmp(const CHAR* a_label, SZ a_size, const CHAR* b_label, SZ b_size
     a_off = md_skip_unicode_whitespace(a_label, 0, a_size);
     b_off = md_skip_unicode_whitespace(b_label, 0, b_size);
-    while(a_off < a_size || a_fi_off < a_fi.n_codepoints ||
-          b_off < b_size || b_fi_off < b_fi.n_codepoints)
+    while(!a_reached_end || !b_reached_end)
     {
         /* If needed, load fold info for next char. */
         if(a_fi_off >= a_fi.n_codepoints) {
             a_fi_off = 0;
             a_off = md_link_label_cmp_load_fold_info(a_label, a_off, a_size, &a_fi);
+            a_reached_end = (a_off >= a_size);
         }
         if(b_fi_off >= b_fi.n_codepoints) {
             b_fi_off = 0;
             b_off = md_link_label_cmp_load_fold_info(b_label, b_off, b_size, &b_fi);
+            b_reached_end = (b_off >= b_size);
         }
         cmp = b_fi.codepoints[b_fi_off] - a_fi.codepoints[a_fi_off];

```

</div></details>
<details><summary><strong>md4c_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|5|1|0|1|1|1|
<p><strong>At src/md4c.c</strong></p>

```patch
@@ -3527,7 +3527,6 @@ md_resolve_links(MD_CTX* ctx, const MD_LINE* lines, int n_lines)
                 /* Do not analyze the label as a standalone link in the next
                  * iteration. */
-                next_index = ctx->marks[next_index].prev;
             }
         } else {
             if(closer->end < ctx->size  &&  CH(closer->end) == _T('(')) {

```

</div></details>
<details><summary><strong>md4c_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|6|1|1|1|1|2|
<p><strong>At src/md4c.c</strong></p>

```patch
@@ -4579,7 +4579,7 @@ md_process_verbatim_block_contents(MD_CTX* ctx, MD_TEXTTYPE text_type, const MD_
         MD_ASSERT(indent >= 0);
         /* Output code indentation. */
-        while(indent > (int) indent_chunk_size) {
+        while(indent > (int) SIZEOF_ARRAY(indent_chunk_str)) {
             MD_TEXT(text_type, indent_chunk_str, indent_chunk_size);
             indent -= indent_chunk_size;
         }

```

</div></details>
<details><summary><strong>md4c_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|7|1|1|1|1|2|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -3725,7 +3725,7 @@ md_analyze_emph(MD_CTX* ctx, int mark_index)
         if(opener != NULL) {
             SZ opener_size = opener->end - opener->beg;
             SZ closer_size = mark->end - mark->beg;
-            MD_MARKCHAIN* opener_chain = md_mark_chain(ctx, opener_index);
+            MD_MARKCHAIN* opener_chain = md_mark_chain(ctx, mark_index);
             if(opener_size > closer_size) {
                 opener_index = md_split_emph_mark(ctx, opener_index, closer_size);

```

</div></details>
<details><summary><strong>md4c_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|8|1|1|1|1|2|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5486,7 +5486,7 @@ md_is_container_mark(MD_CTX* ctx, unsigned indent, OFF beg, OFF* p_end, MD_CONTA
         p_container->start = p_container->start * 10 + CH(off) - _T('0');
         off++;
     }
-    if(off > beg  &&  off+1 < ctx->size  &&
+    if(off+1 < ctx->size  &&
        (CH(off) == _T('.') || CH(off) == _T(')'))  &&
        (ISBLANK(off+1) || ISNEWLINE(off+1)))
     {

```

</div></details>
<details><summary><strong>md4c_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|9|1|1|1|1|2|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -5700,7 +5700,7 @@ md_analyze_line(MD_CTX* ctx, OFF beg, OFF* p_end,
            md_is_container_mark(ctx, line->indent, off, &off, &container))
         {
             if(pivot_line->type == MD_LINE_TEXT  &&  n_parents == ctx->n_containers  &&
-                        (off >= ctx->size || ISNEWLINE(off))  &&  container.ch != _T('>'))
+                        (off >= ctx->size || ISNEWLINE(off)))
             {
                 /* Noop. List mark followed by a blank line cannot interrupt a paragraph. */
             } else if(pivot_line->type == MD_LINE_TEXT  &&  n_parents == ctx->n_containers  &&

```

</div></details>
<details><summary><strong>md4c_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|md4c|10|1|0|1|1|1|
<p><strong>At md4c/md4c.c</strong></p>

```patch
@@ -4739,7 +4739,6 @@ md_consume_link_reference_definitions(MD_CTX* ctx)
             /* Remove complete block. */
             ctx->n_block_bytes -= n * sizeof(MD_LINE);
             ctx->n_block_bytes -= sizeof(MD_BLOCK);
-            ctx->current_block = NULL;
         } else {
             /* Remove just some initial lines from the block. */
             memmove(lines, lines + n, (n_lines - n) * sizeof(MD_LINE));

```

</div></details>
<details><summary><strong>ndpi_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|ndpi|1|1|1|1|1|2|
<p><strong>At src/lib/protocols/tls.c</strong></p>

```patch
@@ -243,7 +243,7 @@ static void processCertificateElements(struct ndpi_detection_module_struct *ndpi
 				       u_int16_t p_offset, u_int16_t certificate_len) {
   struct ndpi_packet_struct *packet = &flow->packet;
   u_int num_found = 0, i;
-  char buffer[64] = { '\0' }, rdnSeqBuf[2048] = { '\0' };
+  char buffer[64] = { '\0' }, rdnSeqBuf[1024] = { '\0' };
   u_int rdn_len = 0;
 #ifdef DEBUG_TLS

```

</div></details>
<details><summary><strong>ndpi_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|ndpi|2|1|0|1|1|1|
<p><strong>At src/lib/ndpi_main.c</strong></p>

```patch
@@ -4687,7 +4687,6 @@ ndpi_protocol ndpi_detection_process_packet(struct ndpi_detection_module_struct
        && (found->proto->protoId != ret.master_protocol)) {
       // printf("******** %u / %u\n", found->proto->protoId, ret.master_protocol);
-      if(!ndpi_check_protocol_port_mismatch_exceptions(ndpi_str, flow, found, &ret))
 	NDPI_SET_BIT(flow->risk, NDPI_KNOWN_PROTOCOL_ON_NON_STANDARD_PORT);
     } else if(default_ports && (default_ports[0] != 0)) {
       u_int8_t found = 0, i;

```

</div></details>
<details><summary><strong>ndpi_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|ndpi|3|1|1|2|1|3|
<p><strong>At src/lib/protocols/syslog.c</strong></p>

```patch
@@ -73,8 +73,7 @@ void ndpi_search_syslog(struct ndpi_detection_module_struct
         if (ndpi_isalnum(packet->payload[i]) == 0)
         {
             if (packet->payload[i] == ' ' || packet->payload[i] == ':' ||
-                packet->payload[i] == '=' || packet->payload[i] == '[' ||
-                packet->payload[i] == '-')
+                packet->payload[i] == '=')
             {
                 break;
             }

```

</div></details>
<details><summary><strong>ndpi_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|ndpi|4|1|0|5|1|5|
<p><strong>At src/lib/protocols/http.c</strong></p>

```patch
@@ -414,11 +414,6 @@ static void ndpi_http_parse_subprotocol(struct ndpi_detection_module_struct *ndp
       }
     }
-    if (flow->http.url != NULL &&
-        strstr(flow->http.url, "micloud.xiaomi.net") != NULL)
-    {
-      ndpi_set_detected_protocol(ndpi_struct, flow, NDPI_PROTOCOL_XIAOMI, NDPI_PROTOCOL_HTTP, NDPI_CONFIDENCE_DPI);
-    }
   }
 }

```

</div></details>
<details><summary><strong>openssl_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|1|1|7|11|3|18|
<p><strong>At crypto/pem/pem_lib.c</strong></p>

```patch
@@ -806,7 +806,7 @@ static int get_header_and_data(BIO *bp, BIO **header, BIO **data, char *name,
 {
     BIO *tmp = *header;
     char *linebuf, *p;
-    int len, line, ret = 0, end = 0, prev_partial_line_read = 0, partial_line_read = 0;
+    int len, line, ret = 0, end = 0;
     /* 0 if not seen (yet), 1 if reading header, 2 if finished header */
     enum header_status got_header = MAYBE_HEADER;
     unsigned int flags_mask;
@@ -833,8 +833,6 @@ static int get_header_and_data(BIO *bp, BIO **header, BIO **data, char *name,
          * has been read. Keep the previous value to ignore newlines that
          * appear due to reading a line up until the char before the newline.
          */
-        prev_partial_line_read = partial_line_read;
-        partial_line_read = len == LINESIZE-1 && linebuf[LINESIZE-2] != '\n';
         if (got_header == MAYBE_HEADER) {
             if (memchr(linebuf, ':', len) != NULL)
@@ -850,15 +848,13 @@ static int get_header_and_data(BIO *bp, BIO **header, BIO **data, char *name,
              * If previous line has been read only partially this newline is a
              * regular newline at the end of a line and not an empty line.
              */
-            if (!prev_partial_line_read) {
-                if (got_header == POST_HEADER) {
-                    /* Another blank line is an error. */
-                    PEMerr(PEM_F_GET_HEADER_AND_DATA, PEM_R_BAD_END_LINE);
-                    goto err;
-                }
-                got_header = POST_HEADER;
-                tmp = *data;
+            if (got_header == POST_HEADER) {
+                /* Another blank line is an error. */
+                PEMerr(PEM_F_GET_HEADER_AND_DATA, PEM_R_BAD_END_LINE);
+                goto err;
             }
+            got_header = POST_HEADER;
+            tmp = *data;
             continue;
         }

```

</div></details>
<details><summary><strong>openssl_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|2|1|1|2|1|3|
<p><strong>At crypto/bio/b_print.c</strong></p>

```patch
@@ -640,8 +640,7 @@ fmtfp(char **sbuffer,
      * of ULONG_MAX to avoid using imprecise floating point values.
      * The second condition is necessary to catch NaN values.
      */
-    if (ufvalue >= (double)(ULONG_MAX - 65535) + 65536.0
-            || !(ufvalue == ufvalue) /* NaN */) {
+    if (ufvalue > ULONG_MAX) {
         /* Number too big */
         return 0;
     }

```

</div></details>
<details><summary><strong>openssl_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|3|1|0|1|1|1|
<p><strong>At crypto/evp/ctrl_params_translate.c</strong></p>

```patch
@@ -1564,7 +1564,6 @@ static int get_payload_public_key(enum state state,
     ctx->p2 = NULL;
     switch (EVP_PKEY_get_base_id(pkey)) {
 #ifndef OPENSSL_NO_DH
-    case EVP_PKEY_DHX:
     case EVP_PKEY_DH:
         switch (ctx->params->data_type) {
         case OSSL_PARAM_OCTET_STRING:

```

</div></details>
<details><summary><strong>openssl_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|4|1|3|4|3|7|
<p><strong>At crypto/bn/bn_div.c</strong></p>

```patch
@@ -268,7 +268,7 @@ int bn_div_fixed_top(BIGNUM *dv, BIGNUM *rm, const BIGNUM *num,
     BIGNUM *tmp, *snum, *sdiv, *res;
     BN_ULONG *resp, *wnum, *wnumtop;
     BN_ULONG d0, d1;
-    int num_n, div_n, num_neg;
+    int num_n, div_n;
     assert(divisor->top > 0 && divisor->d[divisor->top - 1] != 0);
@@ -326,8 +326,7 @@ int bn_div_fixed_top(BIGNUM *dv, BIGNUM *rm, const BIGNUM *num,
     /* Setup quotient */
     if (!bn_wexpand(res, loop))
         goto err;
-    num_neg = num->neg;
-    res->neg = (num_neg ^ divisor->neg);
+    res->neg = (num->neg ^ divisor->neg);
     res->top = loop;
     res->flags |= BN_FLG_FIXED_TOP;
     resp = &(res->d[loop]);
@@ -443,7 +442,7 @@ int bn_div_fixed_top(BIGNUM *dv, BIGNUM *rm, const BIGNUM *num,
         *--resp = q;
     }
     /* snum holds remainder, it's as wide as divisor */
-    snum->neg = num_neg;
+    snum->neg = num->neg;
     snum->top = div_n;
     snum->flags |= BN_FLG_FIXED_TOP;
     if (rm != NULL)

```

</div></details>
<details><summary><strong>openssl_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|5|1|8|10|1|18|
<p><strong>At crypto/x509/v3_purp.c</strong></p>

```patch
@@ -362,20 +362,18 @@ static int setup_crldp(X509 *x)
 }
 /* Check that issuer public key algorithm matches subject signature algorithm */
-static int check_sig_alg_match(const EVP_PKEY *issuer_key, const X509 *subject)
+static int check_sig_alg_match(const EVP_PKEY *pkey, const X509 *subject)
 {
-    int signer_nid, subj_sig_nid;
+    int pkey_nid;
-    if (issuer_key == NULL)
+    if (pkey == NULL)
         return X509_V_ERR_NO_ISSUER_PUBLIC_KEY;
-    signer_nid = EVP_PKEY_base_id(issuer_key);
     if (OBJ_find_sigid_algs(OBJ_obj2nid(subject->cert_info.signature.algorithm),
-                            NULL, &subj_sig_nid) == 0)
-         return X509_V_ERR_UNSUPPORTED_SIGNATURE_ALGORITHM;
-    if (signer_nid == EVP_PKEY_type(subj_sig_nid)
-        || (signer_nid == NID_rsaEncryption && subj_sig_nid == NID_rsassaPss))
-        return X509_V_OK;
-    return X509_V_ERR_SIGNATURE_ALGORITHM_MISMATCH;
+                            NULL, &pkey_nid) == 0)
+        return X509_V_ERR_UNSUPPORTED_SIGNATURE_ALGORITHM;
+    if (EVP_PKEY_type(pkey_nid) != EVP_PKEY_base_id(pkey))
+        return X509_V_ERR_SIGNATURE_ALGORITHM_MISMATCH;
+    return X509_V_OK;
 }
 #define V1_ROOT (EXFLAG_V1|EXFLAG_SS)

```

</div></details>
<details><summary><strong>openssl_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|6|1|2|0|2|2|
<p><strong>At crypto/dh/dh_group_params.c</strong></p>

```patch
@@ -34,6 +34,7 @@ static DH *dh_param_init(OSSL_LIB_CTX *libctx, const DH_NAMED_GROUP *group)
     ossl_ffc_named_group_set_pqg(&dh->params, group);
     dh->params.nid = ossl_ffc_named_group_get_uid(group);
+    dh->length = BN_num_bits(dh->params.q);
     dh->dirty_cnt++;
     return dh;
 }
@@ -75,6 +76,7 @@ void ossl_dh_cache_named_group(DH *dh)
             dh->params.q = (BIGNUM *)ossl_ffc_named_group_get_q(group);
         /* cache the nid */
         dh->params.nid = ossl_ffc_named_group_get_uid(group);
+        dh->length = BN_num_bits(dh->params.q);
         dh->dirty_cnt++;
     }
 }

```

</div></details>
<details><summary><strong>openssl_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|7|1|16|5|1|21|
<p><strong>At crypto/rsa/rsa_sp800_56b_check.c</strong></p>

```patch
@@ -222,17 +222,28 @@ int ossl_rsa_check_private_exponent(const RSA *rsa, int nbits, BN_CTX *ctx)
  * Check exponent is odd.
  * For FIPS also check the bit length is in the range [17..256]
  */
+#ifndef FIPS_MODULE
+static int bn_is_three(const BIGNUM *bn)
+{
+    BIGNUM *num = BN_dup(bn);
+    int ret = (num != NULL && BN_sub_word(num, 3) && BN_is_zero(num));
+
+    BN_free(num);
+    return ret;
+}
+#endif /* FIPS_MODULE */
+
 int ossl_rsa_check_public_exponent(const BIGNUM *e)
 {
-#ifdef FIPS_MODULE
     int bitlen;
+#ifndef FIPS_MODULE
+    if (bn_is_three(e))
+        return 1;
+#endif /* FIPS_MODULE */
+
     bitlen = BN_num_bits(e);
     return (BN_is_odd(e) && bitlen > 16 && bitlen < 257);
-#else
-    /* Allow small exponents larger than 1 for legacy purposes */
-    return BN_is_odd(e) && BN_cmp(e, BN_value_one()) > 0;
-#endif /* FIPS_MODULE */
 }
 /*

```

</div></details>
<details><summary><strong>openssl_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|8|1|0|3|1|3|
<p><strong>At crypto/evp/ctrl_params_translate.c</strong></p>

```patch
@@ -2097,9 +2097,6 @@ static const struct translation_st evp_pkey_ctx_translations[] = {
      * SipHash
      * ======
      */
-    { SET, -1, -1, EVP_PKEY_OP_TYPE_SIG,
-      EVP_PKEY_CTRL_SET_DIGEST_SIZE, "digestsize", NULL,
-      OSSL_MAC_PARAM_SIZE, OSSL_PARAM_UNSIGNED_INTEGER, NULL },
     /*-
      * TLS1-PRF

```

</div></details>
<details><summary><strong>openssl_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|9|1|0|5|1|5|
<p><strong>At crypto/ffc/ffc_params_validate.c</strong></p>

```patch
@@ -99,11 +99,6 @@ int ffc_params_simple_validate(OPENSSL_CTX *libctx, FFC_PARAMS *params, int type
     params->flags = FFC_PARAM_FLAG_VALIDATE_G;
     params->gindex = FFC_UNVERIFIABLE_GINDEX;
-#ifndef FIPS_MODULE
-    if (save_flags & FFC_PARAM_FLAG_VALIDATE_LEGACY)
-        ret = ffc_params_FIPS186_2_validate(libctx, params, type, &res, NULL);
-    else
-#endif
         ret = ffc_params_FIPS186_4_validate(libctx, params, type, &res, NULL);
     params->flags = save_flags;
     params->gindex = save_gindex;

```

</div></details>
<details><summary><strong>openssl_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|10|3|4|13|5|17|
<p><strong>At crypto/ffc/ffc_params_validate.c</strong></p>

```patch
@@ -152,12 +152,8 @@ int ossl_ffc_params_full_validate(OSSL_LIB_CTX *libctx, const FFC_PARAMS *params
                                               res, NULL);
 #else
     if (params->seed != NULL) {
-        if (params->flags & FFC_PARAM_FLAG_VALIDATE_LEGACY)
-            return ossl_ffc_params_FIPS186_2_validate(libctx, params, paramstype,
-                                                      res, NULL);
-        else
-            return ossl_ffc_params_FIPS186_4_validate(libctx, params, paramstype,
-                                                      res, NULL);
+        return ossl_ffc_params_FIPS186_4_validate(libctx, params, paramstype,
+                                                  res, NULL);
     } else {
         int ret = 0;

```
<p><strong>At include/crypto/dsa.h</strong></p>

```patch
@@ -17,7 +17,6 @@
 #define DSA_PARAMGEN_TYPE_FIPS_186_4   0   /* Use FIPS186-4 standard */
 #define DSA_PARAMGEN_TYPE_FIPS_186_2   1   /* Use legacy FIPS186-2 standard */
-#define DSA_PARAMGEN_TYPE_FIPS_DEFAULT 2
 DSA *ossl_dsa_new(OSSL_LIB_CTX *libctx);
 void ossl_dsa_set0_libctx(DSA *d, OSSL_LIB_CTX *libctx);

```
<p><strong>At providers/implementations/keymgmt/dsa_kmgmt.c</strong></p>

```patch
@@ -78,7 +78,7 @@ static const DSA_GENTYPE_NAME2ID dsatype2id[]=
 #ifdef FIPS_MODULE
     { "default", DSA_PARAMGEN_TYPE_FIPS_186_4 },
 #else
-    { "default", DSA_PARAMGEN_TYPE_FIPS_DEFAULT },
+    { "default", DSA_PARAMGEN_TYPE_FIPS_186_2 },
 #endif
     { "fips186_4", DSA_PARAMGEN_TYPE_FIPS_186_4 },
     { "fips186_2", DSA_PARAMGEN_TYPE_FIPS_186_2 },
@@ -382,7 +382,7 @@ static void *dsa_gen_init(void *provctx, int selection,
 #ifdef FIPS_MODULE
         gctx->gen_type = DSA_PARAMGEN_TYPE_FIPS_186_4;
 #else
-        gctx->gen_type = DSA_PARAMGEN_TYPE_FIPS_DEFAULT;
+        gctx->gen_type = DSA_PARAMGEN_TYPE_FIPS_186_2;
 #endif
         gctx->gindex = -1;
         gctx->pcounter = -1;
@@ -527,10 +527,6 @@ static void *dsa_gen(void *genctx, OSSL_CALLBACK *osslcb, void *cbarg)
     if (dsa == NULL)
         return NULL;
-    if (gctx->gen_type == DSA_PARAMGEN_TYPE_FIPS_DEFAULT)
-        gctx->gen_type = (gctx->pbits >= 2048 ? DSA_PARAMGEN_TYPE_FIPS_186_4 :
-                                                DSA_PARAMGEN_TYPE_FIPS_186_2);
-
     gctx->cb = osslcb;
     gctx->cbarg = cbarg;
     gencb = BN_GENCB_new();

```

</div></details>
<details><summary><strong>openssl_11</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|11|2|15|17|4|32|
<p><strong>At crypto/x509/x509_cmp.c</strong></p>

```patch
@@ -142,8 +142,6 @@ int X509_cmp(const X509 *a, const X509 *b)
 {
     int rv;
-    if (a == b) /* for efficiency */
-        return 0;
     /* ensure hash is valid */
     if (X509_check_purpose((X509 *)a, -1, 0) != 1)
         return -2;

```
<p><strong>At crypto/x509/x509_vfy.c</strong></p>

```patch
@@ -303,16 +303,6 @@ int X509_verify_cert(X509_STORE_CTX *ctx)
     return ret;
 }
-static int sk_X509_contains(STACK_OF(X509) *sk, X509 *cert)
-{
-    int i, n = sk_X509_num(sk);
-
-    for (i = 0; i < n; i++)
-        if (X509_cmp(sk_X509_value(sk, i), cert) == 0)
-            return 1;
-    return 0;
-}
-
 /*
  * Find in given STACK_OF(X509) sk a non-expired issuer cert (if any) of given cert x.
  * The issuer must not be the same as x and must not yet be in ctx->chain, where the
@@ -329,9 +319,7 @@ static X509 *find_issuer(X509_STORE_CTX *ctx, STACK_OF(X509) *sk, X509 *x)
          * Below check 'issuer != x' is an optimization and safety precaution:
          * Candidate issuer cert cannot be the same as the subject cert 'x'.
          */
-        if (issuer != x && ctx->check_issued(ctx, x, issuer)
-            && (((x->ex_flags & EXFLAG_SI) != 0 && sk_X509_num(ctx->chain) == 1)
-                || !sk_X509_contains(ctx->chain, issuer))) {
+        if (issuer != x && ctx->check_issued(ctx, x, issuer)) {
             rv = issuer;
             if (x509_check_cert_time(ctx, rv, -1))
                 break;
@@ -341,9 +329,21 @@ static X509 *find_issuer(X509_STORE_CTX *ctx, STACK_OF(X509) *sk, X509 *x)
 }
 /* Check that the given certificate 'x' is issued by the certificate 'issuer' */
-static int check_issued(ossl_unused X509_STORE_CTX *ctx, X509 *x, X509 *issuer)
+static int check_issued(X509_STORE_CTX *ctx, X509 *x, X509 *issuer)
 {
-    return x509_likely_issued(issuer, x) == X509_V_OK;
+    if (x509_likely_issued(issuer, x) != X509_V_OK)
+        return 0;
+    if ((x->ex_flags & EXFLAG_SI) == 0 || sk_X509_num(ctx->chain) != 1) {
+        int i;
+        X509 *ch;
+
+        for (i = 0; i < sk_X509_num(ctx->chain); i++) {
+            ch = sk_X509_value(ctx->chain, i);
+            if (ch == issuer || X509_cmp(ch, issuer) == 0)
+                return 0;
+        }
+    }
+    return 1;
 }
 /* Alternative lookup method: look from a STACK stored in other_ctx */

```

</div></details>
<details><summary><strong>openssl_12</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|12|1|0|5|1|5|
<p><strong>At crypto/rand/rand_lib.c</strong></p>

```patch
@@ -469,11 +469,6 @@ static EVP_RAND_CTX *rand_new_drbg(OPENSSL_CTX *libctx, EVP_RAND_CTX *parent,
         EVP_RAND_CTX_free(ctx);
         return NULL;
     }
-    if (!EVP_RAND_instantiate(ctx, 0, 0, NULL, 0)) {
-        RANDerr(0, RAND_R_ERROR_INSTANTIATING_DRBG);
-        EVP_RAND_CTX_free(ctx);
-        return NULL;
-    }
     return ctx;
 }

```

</div></details>
<details><summary><strong>openssl_13</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|13|4|0|8|4|8|
<p><strong>At crypto/rsa/rsa_pmeth.c</strong></p>

```patch
@@ -382,8 +382,6 @@ static int check_padding_md(const EVP_MD *md, int padding)
         case NID_sha256:
         case NID_sha384:
         case NID_sha512:
-        case NID_sha512_224:
-        case NID_sha512_256:
         case NID_md5:
         case NID_md5_sha1:
         case NID_md2:

```
<p><strong>At include/openssl/core_names.h</strong></p>

```patch
@@ -94,8 +94,6 @@ extern "C" {
 #define OSSL_DIGEST_NAME_SHA2_256       "SHA2-256"
 #define OSSL_DIGEST_NAME_SHA2_384       "SHA2-384"
 #define OSSL_DIGEST_NAME_SHA2_512       "SHA2-512"
-#define OSSL_DIGEST_NAME_SHA2_512_224   "SHA2-512/224"
-#define OSSL_DIGEST_NAME_SHA2_512_256   "SHA2-512/256"
 #define OSSL_DIGEST_NAME_MD2            "MD2"
 #define OSSL_DIGEST_NAME_MD4            "MD4"
 #define OSSL_DIGEST_NAME_MDC2           "MDC2"

```
<p><strong>At providers/common/der/der_rsa.c.in</strong></p>

```patch
@@ -62,8 +62,6 @@ int DER_w_algorithmIdentifier_RSA_with(WPACKET *pkt, int tag,
         MD_CASE(sha256);
         MD_CASE(sha384);
         MD_CASE(sha512);
-        MD_CASE(sha512_224);
-        MD_CASE(sha512_256);
         MD_CASE(sha3_224);
         MD_CASE(sha3_256);
         MD_CASE(sha3_384);

```
<p><strong>At providers/implementations/signature/rsa.c</strong></p>

```patch
@@ -129,8 +129,6 @@ static int rsa_get_md_nid(const EVP_MD *md)
         { NID_sha256,    OSSL_DIGEST_NAME_SHA2_256  },
         { NID_sha384,    OSSL_DIGEST_NAME_SHA2_384  },
         { NID_sha512,    OSSL_DIGEST_NAME_SHA2_512  },
-        { NID_sha512_224, OSSL_DIGEST_NAME_SHA2_512_224 },
-        { NID_sha512_256, OSSL_DIGEST_NAME_SHA2_512_256 },
         { NID_md5,       OSSL_DIGEST_NAME_MD5       },
         { NID_md5_sha1,  OSSL_DIGEST_NAME_MD5_SHA1  },
         { NID_md2,       OSSL_DIGEST_NAME_MD2       },

```

</div></details>
<details><summary><strong>openssl_14</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|14|2|17|1|2|18|
<p><strong>At crypto/evp/p_lib.c</strong></p>

```patch
@@ -709,7 +709,7 @@ int EVP_PKEY_assign(EVP_PKEY *pkey, int type, void *key)
     int alias = type;
 #ifndef OPENSSL_NO_EC
-    if ((key != NULL) && (EVP_PKEY_type(type) == EVP_PKEY_EC)) {
+    if (EVP_PKEY_type(type) == EVP_PKEY_EC) {
         const EC_GROUP *group = EC_KEY_get0_group(key);
         if (group != NULL && EC_GROUP_get_curve_name(group) == NID_sm2)

```
<p><strong>At test/testutil/main.c</strong></p>

```patch
@@ -7,13 +7,29 @@
  * https://www.openssl.org/source/license.html
  */
+#include <signal.h>
 #include "../testutil.h"
 #include "output.h"
 #include "tu_local.h"
+static struct sigaction dpp_gcov_sigaction;
+static struct sigaction dpp_orig_sigaction;
+void dpp_sighandler(int signum) {
+#ifdef DPP_ENABLE_GCOV
+  __gcov_flush();
+#endif
+  sigaction(SIGSEGV, &dpp_orig_sigaction, NULL);
+  raise(SIGSEGV);
+}
 int main(int argc, char *argv[])
 {
+   {
+      dpp_gcov_sigaction.sa_handler = dpp_sighandler;
+      sigemptyset(&dpp_gcov_sigaction.sa_mask);
+      dpp_gcov_sigaction.sa_flags = 0;
+      sigaction(SIGSEGV, &dpp_gcov_sigaction, &dpp_orig_sigaction);
+   }
     int ret = EXIT_FAILURE;
     test_open_streams();

```

</div></details>
<details><summary><strong>openssl_15</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|15|1|3|3|1|6|
<p><strong>At crypto/x509/x509_vfy.c</strong></p>

```patch
@@ -328,12 +328,12 @@ static X509 *find_issuer(X509_STORE_CTX *ctx, STACK_OF(X509) *sk, X509 *x)
     for (i = 0; i < sk_X509_num(sk); i++) {
         issuer = sk_X509_value(sk, i);
-        if (ctx->check_issued(ctx, x, issuer)
+        if (issuer != x && ctx->check_issued(ctx, x, issuer)
             && (((x->ex_flags & EXFLAG_SI) != 0 && sk_X509_num(ctx->chain) == 1)
                 || !sk_X509_contains(ctx->chain, issuer))) {
-            if (x509_check_cert_time(ctx, issuer, -1))
-                return issuer;
             rv = issuer;
+            if (x509_check_cert_time(ctx, rv, -1))
+                break;
         }
     }
     return rv;

```

</div></details>
<details><summary><strong>openssl_16</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|16|1|1|1|1|2|
<p><strong>At ssl/ssl_cert.c</strong></p>

```patch
@@ -878,7 +878,7 @@ int ssl_build_cert_chain(SSL *s, SSL_CTX *ctx, int flags)
             untrusted = cpk->chain;
     }
-    xs_ctx = X509_STORE_CTX_new_ex(real_ctx->libctx, real_ctx->propq);
+    xs_ctx = X509_STORE_CTX_new_ex(real_ctx->libctx, ctx->propq);
     if (xs_ctx == NULL) {
         ERR_raise(ERR_LIB_SSL, ERR_R_MALLOC_FAILURE);
         goto err;

```

</div></details>
<details><summary><strong>openssl_17</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|17|1|0|3|2|3|
<p><strong>At crypto/err/err_local.h</strong></p>

```patch
@@ -27,7 +27,6 @@ static ossl_inline void err_clear_data(ERR_STATE *es, size_t i, int deall)
             es->err_data_flags[i] = 0;
         } else if (es->err_data[i] != NULL) {
             es->err_data[i][0] = '\0';
-            es->err_data_flags[i] = ERR_TXT_MALLOCED;
         }
     } else {
         es->err_data[i] = NULL;
@@ -69,8 +68,6 @@ static ossl_inline void err_set_debug(ERR_STATE *es, size_t i,
 static ossl_inline void err_set_data(ERR_STATE *es, size_t i,
                                      void *data, size_t datasz, int flags)
 {
-    if ((es->err_data_flags[i] & ERR_TXT_MALLOCED) != 0)
-        OPENSSL_free(es->err_data[i]);
     es->err_data[i] = data;
     es->err_data_size[i] = datasz;
     es->err_data_flags[i] = flags;

```

</div></details>
<details><summary><strong>openssl_18</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|18|1|6|13|5|19|
<p><strong>At crypto/params_from_text.c</strong></p>

```patch
@@ -28,7 +28,6 @@ static int prepare_from_text(const OSSL_PARAM *paramdefs, const char *key,
                              size_t *buf_n, BIGNUM **tmpbn, int *found)
 {
     const OSSL_PARAM *p;
-    size_t buf_bits;
     /*
      * ishex is used to translate legacy style string controls in hex format
@@ -51,7 +50,7 @@ static int prepare_from_text(const OSSL_PARAM *paramdefs, const char *key,
         if (*ishex)
             BN_hex2bn(tmpbn, value);
         else
-            BN_asc2bn(tmpbn, value);
+            BN_dec2bn(tmpbn, value);
         if (*tmpbn == NULL)
             return 0;
@@ -67,21 +66,18 @@ static int prepare_from_text(const OSSL_PARAM *paramdefs, const char *key,
          * actually have to add 1: -3 - 1 = -4, |-3| = 3 + 1 = 4.
          */
         if (p->data_type == OSSL_PARAM_INTEGER && BN_is_negative(*tmpbn)
-            && !BN_add_word(*tmpbn, 1)) {
+            && !BN_sub_word(*tmpbn, 1)) {
             return 0;
         }
-        buf_bits = (size_t)BN_num_bits(*tmpbn);
-        *buf_n = (buf_bits + 7) / 8;
+        *buf_n = BN_num_bytes(*tmpbn);
         /*
          * TODO(v3.0) is this the right way to do this?  This code expects
          * a zero data size to simply mean "arbitrary size".
          */
         if (p->data_size > 0) {
-            if (buf_bits > p->data_size * 8
-                || (p->data_type == OSSL_PARAM_INTEGER
-                    && buf_bits == p->data_size * 8)) {
+            if (*buf_n >= p->data_size) {
                 ERR_raise(ERR_LIB_CRYPTO, CRYPTO_R_TOO_SMALL_BUFFER);
                 /* Since this is a different error, we don't break */
                 return 0;
@@ -190,11 +186,11 @@ int OSSL_PARAM_allocate_from_text(OSSL_PARAM *to,
     if (!prepare_from_text(paramdefs, key, value, value_n,
                            &paramdef, &ishex, &buf_n, &tmpbn, found))
-        goto err;
+        return 0;
     if ((buf = OPENSSL_zalloc(buf_n > 0 ? buf_n : 1)) == NULL) {
         ERR_raise(ERR_LIB_CRYPTO, ERR_R_MALLOC_FAILURE);
-        goto err;
+        return 0;
     }
     ok = construct_from_text(to, paramdef, value, value_n, ishex,
@@ -203,7 +199,4 @@ int OSSL_PARAM_allocate_from_text(OSSL_PARAM *to,
     if (!ok)
         OPENSSL_free(buf);
     return ok;
- err:
-    BN_free(tmpbn);
-    return 0;
 }

```

</div></details>
<details><summary><strong>openssl_19</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|19|1|0|4|1|4|
<p><strong>At crypto/store/store_lib.c</strong></p>

```patch
@@ -272,10 +272,6 @@ int OSSL_STORE_find(OSSL_STORE_CTX *ctx, const OSSL_STORE_SEARCH *search)
         ERR_raise(ERR_LIB_OSSL_STORE, OSSL_STORE_R_LOADING_STARTED);
         return 0;
     }
-    if (search == NULL) {
-        ERR_raise(ERR_LIB_OSSL_STORE, ERR_R_PASSED_NULL_PARAMETER);
-        return 0;
-    }
     if (ctx->fetched_loader != NULL) {
         OSSL_PARAM_BLD *bld;

```

</div></details>
<details><summary><strong>openssl_20</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|20|1|8|27|5|35|
<p><strong>At crypto/evp/m_sigver.c</strong></p>

```patch
@@ -400,7 +400,7 @@ int EVP_DigestSignFinal(EVP_MD_CTX *ctx, unsigned char *sigret,
                         size_t *siglen)
 {
     int sctx = 0, r = 0;
-    EVP_PKEY_CTX *dctx, *pctx = ctx->pctx;
+    EVP_PKEY_CTX *pctx = ctx->pctx;
     if (pctx == NULL
             || pctx->operation != EVP_PKEY_OP_SIGNCTX
@@ -408,19 +408,8 @@ int EVP_DigestSignFinal(EVP_MD_CTX *ctx, unsigned char *sigret,
             || pctx->op.sig.signature == NULL)
         goto legacy;
-    if (sigret == NULL || (ctx->flags & EVP_MD_CTX_FLAG_FINALISE) != 0)
-        return pctx->op.sig.signature->digest_sign_final(pctx->op.sig.algctx,
-                                                         sigret, siglen,
-                                                         SIZE_MAX);
-    dctx = EVP_PKEY_CTX_dup(pctx);
-    if (dctx == NULL)
-        return 0;
-
-    r = dctx->op.sig.signature->digest_sign_final(dctx->op.sig.algctx,
-                                                  sigret, siglen,
-                                                  SIZE_MAX);
-    EVP_PKEY_CTX_free(dctx);
-    return r;
+    return pctx->op.sig.signature->digest_sign_final(pctx->op.sig.algctx,
+                                                     sigret, siglen, SIZE_MAX);
  legacy:
     if (pctx == NULL || pctx->pmeth == NULL) {
@@ -440,7 +429,8 @@ int EVP_DigestSignFinal(EVP_MD_CTX *ctx, unsigned char *sigret,
         if (ctx->flags & EVP_MD_CTX_FLAG_FINALISE)
             r = pctx->pmeth->signctx(pctx, sigret, siglen, ctx);
         else {
-            dctx = EVP_PKEY_CTX_dup(pctx);
+            EVP_PKEY_CTX *dctx = EVP_PKEY_CTX_dup(pctx);
+
             if (dctx == NULL)
                 return 0;
             r = dctx->pmeth->signctx(dctx, sigret, siglen, ctx);
@@ -526,7 +516,7 @@ int EVP_DigestVerifyFinal(EVP_MD_CTX *ctx, const unsigned char *sig,
     int r = 0;
     unsigned int mdlen = 0;
     int vctx = 0;
-    EVP_PKEY_CTX *dctx, *pctx = ctx->pctx;
+    EVP_PKEY_CTX *pctx = ctx->pctx;
     if (pctx == NULL
             || pctx->operation != EVP_PKEY_OP_VERIFYCTX
@@ -534,17 +524,8 @@ int EVP_DigestVerifyFinal(EVP_MD_CTX *ctx, const unsigned char *sig,
             || pctx->op.sig.signature == NULL)
         goto legacy;
-    if ((ctx->flags & EVP_MD_CTX_FLAG_FINALISE) != 0)
-        return pctx->op.sig.signature->digest_verify_final(pctx->op.sig.algctx,
-                                                           sig, siglen);
-    dctx = EVP_PKEY_CTX_dup(pctx);
-    if (dctx == NULL)
-        return 0;
-
-    r = dctx->op.sig.signature->digest_verify_final(dctx->op.sig.algctx,
-                                                    sig, siglen);
-    EVP_PKEY_CTX_free(dctx);
-    return r;
+    return pctx->op.sig.signature->digest_verify_final(pctx->op.sig.algctx,
+                                                       sig, siglen);
  legacy:
     if (pctx == NULL || pctx->pmeth == NULL) {

```

</div></details>
<details><summary><strong>openssl_21</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|21|1|0|4|4|4|
<p><strong>At crypto/evp/pmeth_lib.c</strong></p>

```patch
@@ -500,7 +500,6 @@ EVP_PKEY_CTX *EVP_PKEY_CTX_dup(const EVP_PKEY_CTX *pctx)
                 = pctx->op.kex.exchange->dupctx(pctx->op.kex.algctx);
             if (rctx->op.kex.algctx == NULL) {
                 EVP_KEYEXCH_free(rctx->op.kex.exchange);
-                rctx->op.kex.exchange = NULL;
                 goto err;
             }
             return rctx;
@@ -518,7 +517,6 @@ EVP_PKEY_CTX *EVP_PKEY_CTX_dup(const EVP_PKEY_CTX *pctx)
                 = pctx->op.sig.signature->dupctx(pctx->op.sig.algctx);
             if (rctx->op.sig.algctx == NULL) {
                 EVP_SIGNATURE_free(rctx->op.sig.signature);
-                rctx->op.sig.signature = NULL;
                 goto err;
             }
             return rctx;
@@ -536,7 +534,6 @@ EVP_PKEY_CTX *EVP_PKEY_CTX_dup(const EVP_PKEY_CTX *pctx)
                 = pctx->op.ciph.cipher->dupctx(pctx->op.ciph.algctx);
             if (rctx->op.ciph.algctx == NULL) {
                 EVP_ASYM_CIPHER_free(rctx->op.ciph.cipher);
-                rctx->op.ciph.cipher = NULL;
                 goto err;
             }
             return rctx;
@@ -554,7 +551,6 @@ EVP_PKEY_CTX *EVP_PKEY_CTX_dup(const EVP_PKEY_CTX *pctx)
                 = pctx->op.encap.kem->dupctx(pctx->op.encap.algctx);
             if (rctx->op.encap.algctx == NULL) {
                 EVP_KEM_free(rctx->op.encap.kem);
-                rctx->op.encap.kem = NULL;
                 goto err;
             }
             return rctx;

```

</div></details>
<details><summary><strong>openssl_22</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|22|1|1|7|2|8|
<p><strong>At ssl/statem/extensions_clnt.c</strong></p>

```patch
@@ -234,7 +234,7 @@ EXT_RETURN tls_construct_ctos_supported_groups(SSL *s, WPACKET *pkt,
         }
     }
     if (!WPACKET_close(pkt) || !WPACKET_close(pkt)) {
-        if (added == 0)
+        if (added == 0 || (tls13added == 0 && max_version == TLS1_3_VERSION))
             SSLfatal_data(s, SSL_AD_INTERNAL_ERROR, SSL_R_NO_SUITABLE_GROUPS,
                           "No groups enabled for max supported SSL/TLS version");
         else
@@ -242,12 +242,6 @@ EXT_RETURN tls_construct_ctos_supported_groups(SSL *s, WPACKET *pkt,
         return EXT_RETURN_FAIL;
     }
-    if (tls13added == 0 && max_version == TLS1_3_VERSION) {
-        SSLfatal_data(s, SSL_AD_INTERNAL_ERROR, SSL_R_NO_SUITABLE_GROUPS,
-                      "No groups enabled for max supported SSL/TLS version");
-        return EXT_RETURN_FAIL;
-    }
-
     return EXT_RETURN_SENT;
 }

```

</div></details>
<details><summary><strong>openssl_23</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|23|3|4|11|4|15|
<p><strong>At crypto/rsa/rsa_local.h</strong></p>

```patch
@@ -14,6 +14,7 @@
 #include "crypto/rsa.h"
 #define RSA_MAX_PRIME_NUM       5
+#define RSA_MIN_MODULUS_BITS    512
 typedef struct rsa_prime_info_st {
     BIGNUM *r;

```
<p><strong>At include/crypto/rsa.h</strong></p>

```patch
@@ -16,8 +16,6 @@
 # include <openssl/x509.h>
 # include "crypto/types.h"
-#define RSA_MIN_MODULUS_BITS    512
-
 typedef struct rsa_pss_params_30_st {
     int hash_algorithm_nid;
     struct {

```
<p><strong>At providers/implementations/keymgmt/rsa_kmgmt.c</strong></p>

```patch
@@ -19,7 +19,6 @@
 #include <openssl/err.h>
 #include <openssl/rsa.h>
 #include <openssl/evp.h>
-#include <openssl/proverr.h>
 #include "prov/implementations.h"
 #include "prov/providercommon.h"
 #include "prov/provider_ctx.h"
@@ -474,14 +473,9 @@ static int rsa_gen_set_params(void *genctx, const OSSL_PARAM params[])
     if (params == NULL)
         return 1;
-    if ((p = OSSL_PARAM_locate_const(params, OSSL_PKEY_PARAM_RSA_BITS)) != NULL) {
-        if (!OSSL_PARAM_get_size_t(p, &gctx->nbits))
-            return 0;
-        if (gctx->nbits < RSA_MIN_MODULUS_BITS) {
-            ERR_raise(ERR_LIB_PROV, PROV_R_KEY_SIZE_TOO_SMALL);
-            return 0;
-        }
-    }
+    if ((p = OSSL_PARAM_locate_const(params, OSSL_PKEY_PARAM_RSA_BITS)) != NULL
+        && !OSSL_PARAM_get_size_t(p, &gctx->nbits))
+        return 0;
     if ((p = OSSL_PARAM_locate_const(params, OSSL_PKEY_PARAM_RSA_PRIMES)) != NULL
         && !OSSL_PARAM_get_size_t(p, &gctx->primes))
         return 0;

```

</div></details>
<details><summary><strong>openssl_24</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|24|1|1|1|1|2|
<p><strong>At crypto/pem/pem_pk8.c</strong></p>

```patch
@@ -99,7 +99,7 @@ static int do_pk8pkey(BIO *bp, const EVP_PKEY *x, int isder, int nid,
      * (e.g. NID_pbe_WithSHA1And2_Key_TripleDES_CBC). Just use the legacy
      * path if the NID is passed.
      */
-    if (nid == -1 && OSSL_ENCODER_CTX_get_num_encoders(ctx) != 0) {
+    if (OSSL_ENCODER_CTX_get_num_encoders(ctx) != 0) {
         ret = 1;
         if (enc != NULL) {
             ret = 0;

```

</div></details>
<details><summary><strong>openssl_25</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|25|1|0|2|1|2|
<p><strong>At crypto/pkcs12/p12_sbag.c</strong></p>

```patch
@@ -212,11 +212,9 @@ PKCS12_SAFEBAG *PKCS12_SAFEBAG_create_pkcs8_encrypt_ex(int pbe_nid,
     EVP_CIPHER *pbe_ciph_fetch = NULL;
     X509_SIG *p8;
-    ERR_set_mark();
     pbe_ciph = pbe_ciph_fetch = EVP_CIPHER_fetch(ctx, OBJ_nid2sn(pbe_nid), propq);
     if (pbe_ciph == NULL)
         pbe_ciph = EVP_get_cipherbynid(pbe_nid);
-    ERR_pop_to_mark();
     if (pbe_ciph != NULL)
         pbe_nid = -1;

```

</div></details>
<details><summary><strong>openssl_26</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|26|1|0|1|1|1|
<p><strong>At crypto/x509/x509_vpm.c</strong></p>

```patch
@@ -199,7 +199,6 @@ int X509_VERIFY_PARAM_inherit(X509_VERIFY_PARAM *dest,
             return 0;
     }
-    x509_verify_param_copy(hostflags, 0);
     if (test_x509_verify_param_copy(hosts, NULL)) {
         sk_OPENSSL_STRING_pop_free(dest->hosts, str_free);

```

</div></details>
<details><summary><strong>openssl_27</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|27|1|4|4|3|8|
<p><strong>At ssl/ssl_stat.c</strong></p>

```patch
@@ -137,9 +137,9 @@ const char *SSL_state_string(const SSL *s)
     case TLS_ST_CW_NEXT_PROTO:
         return "TWNP";
     case TLS_ST_BEFORE:
-        return "PINIT";
+        return "PINIT ";
     case TLS_ST_OK:
-        return "SSLOK";
+        return "SSLOK ";
     case TLS_ST_CW_CLNT_HELLO:
         return "TWCH";
     case TLS_ST_CR_SRVR_HELLO:
@@ -201,7 +201,7 @@ const char *SSL_state_string(const SSL *s)
     case TLS_ST_CR_CERT_VRFY:
         return "TRSCV";
     case TLS_ST_SW_CERT_VRFY:
-        return "TWSCV";
+        return "TRSCV";
     case TLS_ST_CR_HELLO_REQ:
         return "TRHR";
     case TLS_ST_SW_KEY_UPDATE:
@@ -221,7 +221,7 @@ const char *SSL_state_string(const SSL *s)
     case TLS_ST_SR_END_OF_EARLY_DATA:
         return "TWEOED";
     default:
-        return "UNKWN";
+        return "UNKWN ";
     }
 }

```

</div></details>
<details><summary><strong>openssl_28</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|openssl|28|3|2|36|5|38|
<p><strong>At crypto/asn1/a_dup.c</strong></p>

```patch
@@ -9,7 +9,7 @@
 #include <stdio.h>
 #include "internal/cryptlib.h"
-#include <openssl/asn1t.h>
+#include <openssl/asn1.h>
 #ifndef NO_OLD_ASN1
@@ -48,26 +48,14 @@ void *ASN1_dup(i2d_of_void *i2d, d2i_of_void *d2i, const void *x)
 void *ASN1_item_dup(const ASN1_ITEM *it, const void *x)
 {
-    ASN1_aux_cb *asn1_cb = NULL;
     unsigned char *b = NULL;
     const unsigned char *p;
     long i;
-    ASN1_VALUE *ret;
+    void *ret;
     if (x == NULL)
         return NULL;
-    if (it->itype == ASN1_ITYPE_SEQUENCE || it->itype == ASN1_ITYPE_CHOICE
-        || it->itype == ASN1_ITYPE_NDEF_SEQUENCE) {
-        const ASN1_AUX *aux = it->funcs;
-
-        asn1_cb = aux != NULL ? aux->asn1_cb : NULL;
-    }
-
-    if (asn1_cb != NULL
-        && !asn1_cb(ASN1_OP_DUP_PRE, (ASN1_VALUE **)&x, it, NULL))
-        goto auxerr;
-
     i = ASN1_item_i2d(x, &b, it);
     if (b == NULL) {
         ERR_raise(ERR_LIB_ASN1, ERR_R_MALLOC_FAILURE);
@@ -76,14 +64,5 @@ void *ASN1_item_dup(const ASN1_ITEM *it, const void *x)
     p = b;
     ret = ASN1_item_d2i(NULL, &p, i, it);
     OPENSSL_free(b);
-
-    if (asn1_cb != NULL
-        && !asn1_cb(ASN1_OP_DUP_POST, &ret, it, (void *)x))
-        goto auxerr;
-
     return ret;
-
- auxerr:
-    ERR_raise_data(ERR_LIB_ASN1, ASN1_R_AUX_ERROR, "Type=%s", it->sname);
-    return NULL;
 }

```
<p><strong>At crypto/x509/x_x509.c</strong></p>

```patch
@@ -97,17 +97,6 @@ static int x509_cb(int operation, ASN1_VALUE **pval, const ASN1_ITEM *it,
         ASN1_OCTET_STRING_free(ret->distinguishing_id);
         break;
-    case ASN1_OP_DUP_POST:
-        {
-            X509 *old = exarg;
-
-            ret->libctx = old->libctx;
-            ret->propq = old->propq;
-        }
-        break;
-
-    default:
-        break;
     }
     return 1;

```
<p><strong>At include/openssl/asn1t.h.in</strong></p>

```patch
@@ -746,8 +746,6 @@ typedef struct ASN1_STREAM_ARG_st {
 # define ASN1_OP_STREAM_POST     11
 # define ASN1_OP_DETACHED_PRE    12
 # define ASN1_OP_DETACHED_POST   13
-# define ASN1_OP_DUP_PRE         14
-# define ASN1_OP_DUP_POST        15
 /* Macro to implement a primitive type */
 # define IMPLEMENT_ASN1_TYPE(stname) IMPLEMENT_ASN1_TYPE_ex(stname, stname, 0)

```

</div></details>
<details><summary><strong>proj_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|1|1|0|3|1|3|
<p><strong>At src/projections/omerc.cpp</strong></p>

```patch
@@ -191,9 +191,6 @@ PJ *PROJECTION(omerc) {
                 gamma = alpha_c;
         } else
             alpha_c = aasin(P->ctx, D*sin(gamma0 = gamma));
-        if( fabs(fabs(P->phi0) - M_HALFPI) <= TOL ) {
-            return pj_default_destructor(P, PJD_ERR_LAT_0_OR_ALPHA_EQ_90);
-        }
         P->lam0 = lamc - aasin(P->ctx, .5 * (F - 1. / F) *
            tan(gamma0)) / Q->B;
     } else {

```

</div></details>
<details><summary><strong>proj_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|2|1|0|4|1|4|
<p><strong>At src/projections/airy.cpp</strong></p>

```patch
@@ -79,10 +79,6 @@ static PJ_XY s_forward (PJ_LP lp, PJ *P) {           /* Spheroidal, forward */
         }
         if (fabs(s = 1. - cosz) > EPS) {
             t = 0.5 * (1. + cosz);
-            if(t == 0) {
-                proj_errno_set(P, PJD_ERR_TOLERANCE_CONDITION);
-                return xy;
-            }
             Krho = -log(t)/s - Q->Cb / t;
         } else
             Krho = 0.5 - Q->Cb;

```

</div></details>
<details><summary><strong>proj_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|3|1|0|4|1|4|
<p><strong>At src/projections/isea.cpp</strong></p>

```patch
@@ -898,10 +898,6 @@ static int isea_hex(struct isea_dgg *g, int tri,
     quad = isea_ptdi(g, tri, pt, &v);
-    if( v.x < (INT_MIN >> 4) || v.x > (INT_MAX >> 4) )
-    {
-        throw "Invalid shift";
-    }
     hex->x = ((int)v.x << 4) + quad;
     hex->y = v.y;

```

</div></details>
<details><summary><strong>proj_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|4|1|0|3|2|3|
<p><strong>At src/iso19111/io.cpp</strong></p>

```patch
@@ -6899,7 +6899,6 @@ PROJStringParser::Private::buildGeographicCRS(int iStep, int iUnitConvert,
          getNumericValue(getParamValue(step, "lon_0")) != 0.0)) {
         props.set("EXTENSION_PROJ4", projString_);
     }
-    props.set("IMPLICIT_CS", true);
     return GeographicCRS::create(props, datum, cs);
 }
@@ -7390,8 +7389,6 @@ CRSNNPtr PROJStringParser::Private::buildProjectedCRS(
         props.set("EXTENSION_PROJ4", projString_);
     }
-    props.set("IMPLICIT_CS", true);
-
     CRSNNPtr crs = ProjectedCRS::create(props, geogCRS, NN_NO_CHECK(conv), cs);
     if (!hasParamValue(step, "geoidgrids") &&

```

</div></details>
<details><summary><strong>proj_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|5|1|0|3|1|3|
<p><strong>At src/iso19111/c_api.cpp</strong></p>

```patch
@@ -7664,9 +7664,6 @@ int proj_get_suggested_operation(PJ_CONTEXT *ctx, PJ_OBJ_LIST *operations,
     int iExcluded[2] = {-1, -1};
     const auto &preparedOps = opList->getPreparedOperations(ctx);
-    if (preparedOps.empty() && !opList->objects.empty()) {
-        return 0;
-    }
     int idx = pj_get_suggested_operation(ctx, preparedOps, iExcluded, direction,
                                          coord);
     if (idx >= 0) {

```

</div></details>
<details><summary><strong>proj_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|6|1|0|9|1|9|
<p><strong>At src/iso19111/crs.cpp</strong></p>

```patch
@@ -3728,15 +3728,6 @@ ProjectedCRS::identify(const io::AuthorityFactoryPtr &authorityFactory) const {
                         res.emplace_back(crsNN, eqName ? 90 : 70);
                     } else if (crs->nameStr() == thisName &&
                                CRS::getPrivate()->implicitCS_ &&
-                               coordinateSystem()
-                                   ->axisList()[0]
-                                   ->unit()
-                                   ._isEquivalentTo(
-                                       crs->coordinateSystem()
-                                           ->axisList()[0]
-                                           ->unit(),
-                                       util::IComparable::Criterion::
-                                           EQUIVALENT) &&
                                l_baseCRS->_isEquivalentTo(
                                    crs->baseCRS().get(),
                                    util::IComparable::Criterion::

```

</div></details>
<details><summary><strong>proj_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|7|1|1|1|1|2|
<p><strong>At src/iso19111/metadata.cpp</strong></p>

```patch
@@ -1124,7 +1124,7 @@ void Identifier::_exportToJSON(JSONFormatter *formatter) const {
 //! @cond Doxygen_Suppress
 static bool isIgnoredChar(char ch) {
     return ch == ' ' || ch == '_' || ch == '-' || ch == '/' || ch == '(' ||
-           ch == ')' || ch == '.' || ch == '&' || ch == ',';
+           ch == ')' || ch == '.' || ch == '&';
 }
 //! @endcond

```

</div></details>
<details><summary><strong>proj_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|8|2|1|3|2|4|
<p><strong>At src/projections/aea.cpp</strong></p>

```patch
@@ -155,8 +155,6 @@ static PJ *setup(PJ *P) {
     P->inv = e_inverse;
     P->fwd = e_forward;
-    if (fabs(Q->phi1) > M_HALFPI || fabs(Q->phi2) > M_HALFPI)
-        return destructor(P, PJD_ERR_LAT_LARGER_THAN_90);
     if (fabs(Q->phi1 + Q->phi2) < EPS10)
         return destructor(P, PJD_ERR_CONIC_LAT_EQUAL);
     Q->n = sinphi = sin(Q->phi1);

```
<p><strong>At src/strerrno.cpp</strong></p>

```patch
@@ -30,7 +30,7 @@ pj_err_list[] = {
     "acos/asin: |arg| >1.+1e-14",                                      /* -19 */
     "tolerance condition error",                                       /* -20 */
     "conic lat_1 = -lat_2",                                            /* -21 */
-    "lat_0, lat_1 or lat_2 >= 90",                                     /* -22 */
+    "lat_1 >= 90",                                                     /* -22 */
     "lat_1 = 0",                                                       /* -23 */
     "lat_ts >= 90",                                                    /* -24 */
     "no distance between control points",                              /* -25 */

```

</div></details>
<details><summary><strong>proj_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|9|1|1|5|1|6|
<p><strong>At src/projections/urm5.cpp</strong></p>

```patch
@@ -45,11 +45,7 @@ PJ *PROJECTION(urm5) {
     Q->q3 = pj_param(P->ctx, P->params, "dq").f / 3.;
     alpha = pj_param(P->ctx, P->params, "ralpha").f;
     t = Q->n * sin (alpha);
-    const double denom = sqrt (1. - t * t);
-    if( denom == 0 ) {
-        return pj_default_destructor(P, PJD_ERR_LAT_0_OR_ALPHA_EQ_90);
-    }
-    Q->m = cos (alpha) / denom;
+    Q->m = cos (alpha) / sqrt (1. - t * t);
     Q->rmn = 1. / (Q->m * Q->n);
     P->es = 0.;

```

</div></details>
<details><summary><strong>proj_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|10|1|1|1|1|2|
<p><strong>At src/projections/aeqd.cpp</strong></p>

```patch
@@ -151,7 +151,7 @@ oblcon:
                 return xy;
             }
             else
-                return aeqd_e_forward(lp, P);
+                xy.x = xy.y = 0.;
         else {
             xy.y = acos(xy.y);
             xy.y /= sin(xy.y);

```

</div></details>
<details><summary><strong>proj_11</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|11|1|0|4|1|4|
<p><strong>At src/projections/lcc.cpp</strong></p>

```patch
@@ -108,10 +108,6 @@ PJ *PROJECTION(lcc) {
         if (secant) { /* secant cone */
             sinphi = sin(Q->phi2);
             Q->n = log(m1 / pj_msfn(sinphi, cos(Q->phi2), P->es));
-            if (Q->n == 0) {
-                // Not quite, but es is very close to 1...
-                return pj_default_destructor(P, PJD_ERR_ECCENTRICITY_IS_ONE_OR_GREATER);
-            }
             Q->n /= log(ml1 / pj_tsfn(Q->phi2, sinphi, P->e));
         }
         Q->c = (Q->rho0 = m1 * pow(ml1, -Q->n) / Q->n);

```

</div></details>
<details><summary><strong>proj_12</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|12|1|1|6|1|7|
<p><strong>At src/projections/sterea.cpp</strong></p>

```patch
@@ -53,12 +53,7 @@ static PJ_XY e_forward (PJ_LP lp, PJ *P) {          /* Ellipsoidal, forward */
     sinc = sin(lp.phi);
     cosc = cos(lp.phi);
     cosl = cos(lp.lam);
-    const double denom = 1. + Q->sinc0 * sinc + Q->cosc0 * cosc * cosl;
-    if( denom == 0.0 ) {
-        proj_errno_set(P, PJD_ERR_TOLERANCE_CONDITION);
-        return proj_coord_error().xy;
-    }
-    k = P->k0 * Q->R2 / denom;
+    k = P->k0 * Q->R2 / (1. + Q->sinc0 * sinc + Q->cosc0 * cosc * cosl);
     xy.x = k * cosc * sin(lp.lam);
     xy.y = k * (Q->cosc0 * sinc - Q->sinc0 * cosc * cosl);
     return xy;

```

</div></details>
<details><summary><strong>proj_13</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|13|1|0|4|1|4|
<p><strong>At src/ell_set.cpp</strong></p>

```patch
@@ -399,10 +399,6 @@ static int ellps_spherification (PJ *P) {
         break;
     }
-    if (P->a <= 0.) {
-        return proj_errno_set(P, PJD_ERR_MAJOR_AXIS_NOT_GIVEN);
-    }
-
     /* Clean up the ellipsoidal parameters to reflect the sphere */
     P->es = P->e = P->f = 0;
     P->rf = HUGE_VAL;

```

</div></details>
<details><summary><strong>proj_14</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|14|1|2|2|2|4|
<p><strong>At src/iso19111/factory.cpp</strong></p>

```patch
@@ -5642,7 +5642,7 @@ AuthorityFactory::createObjectsFromNameEx(
             sql += "AND deprecated = 1 ";
         }
         if (!approximateMatch) {
-            sql += "AND name = ? ";
+            sql += "AND name LIKE ? ";
             params.push_back(searchedNameWithoutDeprecated);
         }
         if (d->hasAuthorityRestriction()) {
@@ -5672,7 +5672,7 @@ AuthorityFactory::createObjectsFromNameEx(
             sql += "AND ov.deprecated = 1 ";
         }
         if (!approximateMatch) {
-            sql += "AND a.alt_name = ? ";
+            sql += "AND a.alt_name LIKE ? ";
             params.push_back(searchedNameWithoutDeprecated);
         }
         if (d->hasAuthorityRestriction()) {

```

</div></details>
<details><summary><strong>proj_15</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|15|1|0|6|1|6|
<p><strong>At src/iso19111/io.cpp</strong></p>

```patch
@@ -6132,12 +6132,6 @@ static BaseObjectNNPtr createFromUserInput(const std::string &text,
                                            const DatabaseContextPtr &dbContext,
                                            bool usePROJ4InitRules,
                                            PJ_CONTEXT *ctx) {
-    std::size_t idxFirstCharNotSpace = text.find_first_not_of(" \t\r\n");
-    if (idxFirstCharNotSpace > 0 && idxFirstCharNotSpace != std::string::npos) {
-        return createFromUserInput(text.substr(idxFirstCharNotSpace), dbContext,
-                                   usePROJ4InitRules, ctx);
-    }
-
     if (!text.empty() && text[0] == '{') {
         json j;
         try {

```

</div></details>
<details><summary><strong>proj_16</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|16|1|0|3|1|3|
<p><strong>At src/projections/lcc.cpp</strong></p>

```patch
@@ -125,9 +125,6 @@ PJ *PROJECTION(lcc) {
         Q->rho0 *= (fabs(fabs(P->phi0) - M_HALFPI) < EPS10) ? 0. :
             pow(pj_tsfn(P->phi0, sin(P->phi0), P->e), Q->n);
     } else {
-        if( fabs(cosphi) < EPS10 || fabs(cos(Q->phi2)) < EPS10 ) {
-            return pj_default_destructor(P, PJD_ERR_LAT_1_OR_2_ZERO_OR_90);
-        }
         if (secant)
             Q->n = log(cosphi / cos(Q->phi2)) /
                log(tan(M_FORTPI + .5 * Q->phi2) /

```

</div></details>
<details><summary><strong>proj_17</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|17|1|0|2|1|2|
<p><strong>At src/projections/omerc.cpp</strong></p>

```patch
@@ -154,8 +154,6 @@ PJ *PROJECTION(omerc) {
         phi1 = pj_param(P->ctx, P->params, "rlat_1").f;
         lam2 = pj_param(P->ctx, P->params, "rlon_2").f;
         phi2 = pj_param(P->ctx, P->params, "rlat_2").f;
-        if (fabs(phi1) > M_HALFPI || fabs(phi2) > M_HALFPI)
-            return pj_default_destructor(P, PJD_ERR_LAT_LARGER_THAN_90);
         if (fabs(phi1 - phi2) <= TOL ||
             (con = fabs(phi1)) <= TOL ||
             fabs(con - M_HALFPI) <= TOL ||

```

</div></details>
<details><summary><strong>proj_18</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|18|1|0|4|1|4|
<p><strong>At src/projections/tmerc.cpp</strong></p>

```patch
@@ -188,10 +188,6 @@ static PJ_LP approx_s_inv (PJ_XY xy, PJ *P) {
     double h, g;
     h = exp(xy.x / static_cast<struct pj_opaque_approx*>(P->opaque)->esp);
-    if( h == 0 ) {
-        proj_errno_set(P, PJD_ERR_INVALID_X_OR_Y);
-        return proj_coord_error().lp;
-    }
     g = .5 * (h - 1. / h);
     h = cos (P->phi0 + xy.y / static_cast<struct pj_opaque_approx*>(P->opaque)->esp);
     lp.phi = asin(sqrt((1. - h * h) / (1. + g * g)));

```

</div></details>
<details><summary><strong>proj_19</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|19|1|1|2|2|3|
<p><strong>At src/4D_api.cpp</strong></p>

```patch
@@ -362,7 +362,6 @@ size_t proj_trans_generic (
     PJ_COORD coord = {{0,0,0,0}};
     size_t i, nmin;
     double null_broadcast = 0;
-    double invalid_time = HUGE_VAL;
     if (nullptr==P)
         return 0;
@@ -380,7 +379,7 @@ size_t proj_trans_generic (
     if (0==nx) x = &null_broadcast;
     if (0==ny) y = &null_broadcast;
     if (0==nz) z = &null_broadcast;
-    if (0==nt) t = &invalid_time;
+    if (0==nt) t = &null_broadcast;
     /* nothing to do? */
     if (0==nx+ny+nz+nt)

```

</div></details>
<details><summary><strong>proj_20</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|20|1|1|4|1|5|
<p><strong>At src/grids.cpp</strong></p>

```patch
@@ -1899,10 +1899,7 @@ std::unique_ptr<NTv2GridSet> NTv2GridSet::open(PJ_CONTEXT *ctx,
         if (must_swap) {
             // 6 double values: southLat, northLat, eastLon, westLon, resLat,
             // resLon
-            for (int i = 0; i < 6; i++) {
-                swap_words(header + OFFSET_SOUTH_LAT + 16 * i, sizeof(double),
-                           1);
-            }
+            swap_words(header + OFFSET_SOUTH_LAT, sizeof(double), 6);
             swap_words(header + OFFSET_GS_COUNT, sizeof(int), 1);
         }

```

</div></details>
<details><summary><strong>proj_21</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|21|1|0|3|1|3|
<p><strong>At src/projections/laea.cpp</strong></p>

```patch
@@ -248,9 +248,6 @@ PJ *PROJECTION(laea) {
     P->destructor = destructor;
     t = fabs(P->phi0);
-    if (t > M_HALFPI + EPS10 ) {
-        return destructor(P, PJD_ERR_LAT_LARGER_THAN_90);
-    }
     if (fabs(t - M_HALFPI) < EPS10)
         Q->mode = P->phi0 < 0. ? S_POLE : N_POLE;
     else if (fabs(t) < EPS10)

```

</div></details>
<details><summary><strong>proj_22</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|22|1|0|4|1|4|
<p><strong>At src/projections/aea.cpp</strong></p>

```patch
@@ -180,10 +180,6 @@ static PJ *setup(PJ *P) {
                 return destructor(P, 0);
             Q->n = (m1 * m1 - m2 * m2) / (ml2 - ml1);
-            if (Q->n == 0) {
-                // Not quite, but es is very close to 1...
-                return destructor(P, PJD_ERR_ECCENTRICITY_IS_ONE_OR_GREATER);
-            }
         }
         Q->ec = 1. - .5 * P->one_es * log((1. - P->e) /
             (1. + P->e)) / P->e;

```

</div></details>
<details><summary><strong>proj_23</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|23|1|0|4|1|4|
<p><strong>At src/iso19111/c_api.cpp</strong></p>

```patch
@@ -348,10 +348,6 @@ const char *proj_context_get_database_metadata(PJ_CONTEXT *ctx,
         // temporary variable must be used as getDBcontext() might create
         // ctx->cpp_context
         auto osVal(getDBcontext(ctx)->getMetadata(key));
-        if (osVal == nullptr) {
-            ctx->cpp_context->autoCloseDbIfNeeded();
-            return nullptr;
-        }
         ctx->cpp_context->lastDbMetadataItem_ = osVal;
         ctx->cpp_context->autoCloseDbIfNeeded();
         return ctx->cpp_context->lastDbMetadataItem_.c_str();

```

</div></details>
<details><summary><strong>proj_24</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|24|1|0|4|1|4|
<p><strong>At src/projections/labrd.cpp</strong></p>

```patch
@@ -108,10 +108,6 @@ PJ *PROJECTION(labrd) {
         return pj_default_destructor (P, ENOMEM);
     P->opaque = Q;
-    if (P->phi0 == 0.) {
-        return pj_default_destructor(P, PJD_ERR_LAT_0_IS_ZERO);
-    }
-
     Az = pj_param(P->ctx, P->params, "razi").f;
     sinp = sin(P->phi0);
     t = 1. - P->es * sinp * sinp;

```

</div></details>
<details><summary><strong>proj_25</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|25|1|0|6|1|6|
<p><strong>At src/iso19111/operation/coordinateoperationfactory.cpp</strong></p>

```patch
@@ -5346,12 +5346,6 @@ CoordinateOperationFactory::createOperations(
     metadata::ExtentPtr targetCRSExtent;
     auto l_resolvedTargetCRS =
         crs::CRS::getResolvedCRS(l_targetCRS, authFactory, targetCRSExtent);
-    if (context->getSourceAndTargetCRSExtentUse() ==
-        CoordinateOperationContext::SourceTargetCRSExtentUse::NONE) {
-        // Make sure *not* to use CRS extent if requested to ignore it
-        sourceCRSExtent.reset();
-        targetCRSExtent.reset();
-    }
     Private::Context contextPrivate(sourceCRSExtent, targetCRSExtent, context);
     if (context->getSourceAndTargetCRSExtentUse() ==

```

</div></details>
<details><summary><strong>proj_26</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|26|1|2|2|1|4|
<p><strong>At src/iso19111/operation/transformation.cpp</strong></p>

```patch
@@ -2806,14 +2806,14 @@ void Transformation::_exportToPROJString(
                                   common::UnitOfMeasure::ARC_SECOND);
         auto sourceCRSGeog =
-            extractGeographicCRSIfGeographicCRSOrEquivalent(sourceCRS());
+            dynamic_cast<const crs::GeographicCRS *>(sourceCRS().get());
         if (!sourceCRSGeog) {
             throw io::FormattingException(
                 "Can apply Geographic 2D offsets only to GeographicCRS");
         }
         auto targetCRSGeog =
-            extractGeographicCRSIfGeographicCRSOrEquivalent(targetCRS());
+            dynamic_cast<const crs::GeographicCRS *>(targetCRS().get());
         if (!targetCRSGeog) {
             throw io::FormattingException(
                 "Can apply Geographic 2D offsets only to GeographicCRS");

```

</div></details>
<details><summary><strong>proj_27</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|27|1|0|6|1|6|
<p><strong>At src/iso19111/io.cpp</strong></p>

```patch
@@ -3839,12 +3839,6 @@ WKTParser::Private::buildProjectedCRS(const WKTNodeNNPtr &node) {
         ThrowNotExpectedCSType("Cartesian");
     }
-    if (cartesianCS->axisList().size() == 3 &&
-        baseGeodCRS->coordinateSystem()->axisList().size() == 2) {
-        baseGeodCRS = NN_NO_CHECK(util::nn_dynamic_pointer_cast<GeodeticCRS>(
-            baseGeodCRS->promoteTo3D(std::string(), dbContext_)));
-    }
-
     addExtensionProj4ToProp(nodeP, props);
     return ProjectedCRS::create(props, baseGeodCRS, conversion,

```

</div></details>
<details><summary><strong>proj_28</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|proj|28|1|1|4|1|5|
<p><strong>At src/projections/stere.cpp</strong></p>

```patch
@@ -86,10 +86,7 @@ static PJ_XY stere_e_forward (PJ_LP lp, PJ *P) {          /* Ellipsoidal, forwar
         sinphi = -sinphi;
         /*-fallthrough*/
     case N_POLE:
-        if( fabs(lp.phi - M_HALFPI) < 1e-15 )
-            xy.x = 0;
-        else
-            xy.x = Q->akm1 * pj_tsfn (lp.phi, sinphi, P->e);
+        xy.x = Q->akm1 * pj_tsfn (lp.phi, sinphi, P->e);
         xy.y = - xy.x * coslam;
         break;
     }

```

</div></details>
<details><summary><strong>wget2_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wget2|1|1|7|6|5|13|
<p><strong>At src/wget.c</strong></p>

```patch
@@ -2042,8 +2042,9 @@ static void process_response(wget_http_response *resp)
 			&& (!config.level || job->level < config.level + config.page_requisites) ? 1 : 0;
 		if (process_decision) {
 			wget_vector *recurse_iris = NULL;
+			int n_recurse_iris = 0;
 			const void *data = NULL;
-			int64_t size;
+			uint64_t size;
 			const char *filename;
 			if (config.spider || (config.recursive && config.output_document))
@@ -2056,7 +2057,7 @@ static void process_response(wget_http_response *resp)
 			else
 				size = resp->content_length;
-			if ((resp->code == 200 || resp->code == 206) && resp->body && (int64_t) resp->body->length == size)
+			if ((resp->code == 200 || resp->code == 206) && resp->body && resp->body->length == size)
 				data = resp->body->data;
 			if (recurse_decision)
@@ -2065,9 +2066,9 @@ static void process_response(wget_http_response *resp)
 			process_decision = plugin_db_forward_downloaded_file(job->iri, size > 0 ? size : 0, filename, data, recurse_iris);
 			if (recurse_decision) {
-				for (int i = 0; i < wget_vector_size(recurse_iris); i++) {
+				n_recurse_iris = wget_vector_size(recurse_iris);
+				for (int i = 0; i < n_recurse_iris; i++) {
 					wget_iri *iri = (wget_iri *) wget_vector_get(recurse_iris, i);
-
 					queue_url_from_remote(job, "utf-8", iri->uri, 0);
 					wget_iri_free_content(iri);
 				}
@@ -3304,7 +3305,7 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 	// Load partial content
 	if (partial_content) {
 		long long size = get_file_size(unique[0] ? unique : fname);
-		if (size >= 0) {
+		if (size > 0) {
 			fd = open_unique(fname, O_RDONLY | O_BINARY, 0, multiple, unique, sizeof(unique));
 			if (fd >= 0) {
 				size_t rc;
@@ -3723,7 +3724,7 @@ static wget_http_request *http_create_request(const wget_iri *iri, JOB *job)
 		if (config.continue_download) {
 			long long file_size = get_file_size(local_filename);
-			if (file_size >= 0)
+			if (file_size > 0)
 				wget_http_add_header_printf(req, "Range", "bytes=%lld-", file_size);
 		}

```

</div></details>
<details><summary><strong>wget2_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wget2|2|1|3|5|3|8|
<p><strong>At src/wget.c</strong></p>

```patch
@@ -3304,8 +3304,7 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 		if (oflag == O_TRUNC)
 			flag = O_TRUNC;
 	} else if (!config.clobber || (config.recursive && config.directories)) {
-		// debug_printf("oflag=%02x recursive %d directories %d page_requsites %d clobber %d\n",oflag,config.recursive,config.directories,config.page_requisites,config.clobber);
-		if (oflag == O_TRUNC && (!(config.recursive && config.directories) || !config.clobber)) {
+		if (oflag == O_TRUNC && (!(config.recursive && config.directories) || (config.page_requisites && !config.clobber))) {
 			flag = O_EXCL;
 		}
 	} else if (flag != O_APPEND) {
@@ -3372,7 +3371,6 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 	fd = open_unique(fname, O_WRONLY | flag | O_CREAT | O_NONBLOCK | O_BINARY, S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH,
 		multiple, unique, sizeof(unique));
 	// debug_printf("1 fd=%d flag=%02x (%02x %02x %02x) errno=%d %s\n",fd,flag,O_EXCL,O_TRUNC,O_APPEND,errno,fname);
-
 	// Store the "actual" file name (with any extensions that were added present)
 	wget_asprintf(actual_file_name, "%s", unique[0] ? unique : fname);
@@ -3390,13 +3388,13 @@ static int WGET_GCC_NONNULL((1)) prepare_file(wget_http_response *resp, const ch
 		// TODO SAVE UNIQUE-NESS
 	} else {
 		if (fd == -1) {
-			if (errno == EEXIST && is_file(fname)) {
+			if (errno == EEXIST) {
 				error_printf(_("File '%s' already there; not retrieving.\n"), fname);
 				if (config.page_requisites && !config.clobber) {
 					parse_localfile(job, job->local_filename, config.remote_encoding, resp->content_type, job->iri);
 				}
-			} else if (errno == EISDIR || is_directory(fname))
+			} else if (errno == EISDIR)
 				info_printf(_("Directory / file name clash - not saving '%s'\n"), fname);
 			else {
 				error_printf(_("Failed to open '%s' (errno=%d): %s\n"), fname, errno, strerror(errno));

```

</div></details>
<details><summary><strong>wget2_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wget2|3|1|2|3|2|5|
<p><strong>At libwget/decompressor.c</strong></p>

```patch
@@ -530,7 +530,7 @@ wget_decompressor *wget_decompress_open(
 			dc->exit = bzip2_exit;
 		}
 #endif
-	} else if (encoding == wget_content_encoding_lzma || encoding == wget_content_encoding_xz) {
+	} else if (encoding == wget_content_encoding_lzma) {
 #ifdef WITH_LZMA
 		if ((rc = lzma_init(&dc->lzma_strm)) == 0) {
 			dc->decompress = lzma_decompress;
@@ -562,8 +562,7 @@ wget_decompressor *wget_decompress_open(
 	if (!dc->decompress) {
 		// identity
-		if (encoding != wget_content_encoding_identity)
-			debug_printf("Falling back to Content-Encoding 'identity'\n");
+		debug_printf("Falling back to Content-Encoding 'identity'\n");
 		dc->decompress = identity;
 	}

```

</div></details>
<details><summary><strong>wireshark_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|1|1|2|21|1|23|
<p><strong>At epan/ftypes/ftype-integer.c</strong></p>

```patch
@@ -420,32 +420,13 @@ char_repr_len(fvalue_t *fv _U_, ftrepr_t rtype _U_, int field_display _U_)
 static void
 uinteger_to_repr(fvalue_t *fv, ftrepr_t rtype _U_, int field_display, char *buf, unsigned int size)
 {
-	if (((field_display & 0xff) == BASE_HEX) || ((field_display & 0xff) == BASE_HEX_DEC))
+	if ((field_display == BASE_HEX) || (field_display == BASE_HEX_DEC))
 	{
 		/* This format perfectly fits into 11 bytes. */
 		*buf++ = '0';
 		*buf++ = 'x';
-		switch (fv->ftype->ftype) {
-
-		case FT_UINT8:
-			buf = guint8_to_hex(buf, fv->value.uinteger);
-			break;
-
-		case FT_UINT16:
-			buf = word_to_hex(buf, fv->value.uinteger);
-			break;
-
-		case FT_UINT24:
-			buf = guint8_to_hex(buf, (fv->value.uinteger & 0x00ff0000) >> 16);
-			buf = word_to_hex(buf, (fv->value.uinteger & 0x0000ffff));
-			break;
-
-		default:
-			buf = dword_to_hex(buf, fv->value.uinteger);
-			break;
-		}
-
+		buf = dword_to_hex(buf, fv->value.uinteger);
 		*buf++ = '\0';
 	}
 	else

```

</div></details>
<details><summary><strong>wireshark_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|2|1|4|7|1|11|
<p><strong>At epan/wslua/wslua_tvb.c</strong></p>

```patch
@@ -1399,13 +1399,10 @@ WSLUA_METAMETHOD TvbRange__tostring(lua_State* L) {
         return 0;
     }
-    if (tvbr->len == 0) {
-        lua_pushstring(L, "<EMPTY>");
-    } else {
-        str = tvb_bytes_to_str(NULL,tvbr->tvb->ws_tvb,tvbr->offset,tvbr->len);
-        lua_pushstring(L,str);
-        wmem_free(NULL, str);
-    }
+    str = tvb_bytes_to_str(NULL,tvbr->tvb->ws_tvb,tvbr->offset,tvbr->len);
+
+    lua_pushstring(L,str);
+    wmem_free(NULL, str);
     WSLUA_RETURN(1); /* A Lua hex string of the first 24 binary bytes in the `TvbRange`. */
 }

```

</div></details>
<details><summary><strong>wireshark_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|3|1|1|1|1|2|
<p><strong>At epan/dissectors/packet-ip.c</strong></p>

```patch
@@ -2604,7 +2604,7 @@ proto_register_ip(void)
     { &hf_ip_frag_offset,
       { "Fragment offset", "ip.frag_offset", FT_UINT16, BASE_DEC,
-        NULL, 0x0, FRAG_OFFSET_WIDTH_MSG(IP_OFFSET_WIDTH), HFILL }},
+        NULL, 0x1fff, FRAG_OFFSET_WIDTH_MSG(IP_OFFSET_WIDTH), HFILL }},
     { &hf_ip_ttl,
       { "Time to live", "ip.ttl", FT_UINT8, BASE_DEC,

```

</div></details>
<details><summary><strong>wireshark_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|4|1|9|10|3|19|
<p><strong>At epan/crypt/dot11decrypt.c</strong></p>

```patch
@@ -328,8 +328,8 @@ Dot11DecryptCopyKey(PDOT11DECRYPT_SEC_ASSOCIATION sa, PDOT11DECRYPT_KEY_ITEM key
         key->KeyData.Wpa.Cipher = sa->wpa.cipher;
         if (sa->wpa.key_ver==DOT11DECRYPT_WPA_KEY_VER_NOT_CCMP)
             key->KeyType=DOT11DECRYPT_KEY_TYPE_TKIP;
-        else if (sa->wpa.key_ver == 0 || sa->wpa.key_ver == 3 ||
-                 sa->wpa.key_ver == DOT11DECRYPT_WPA_KEY_VER_AES_CCMP)
+        else if (sa->wpa.key_ver == DOT11DECRYPT_WPA_KEY_VER_AES_CCMP ||
+                 sa->wpa.key_ver == 0)
         {
             switch (sa->wpa.cipher) {
                 case 1:
@@ -1587,11 +1587,8 @@ Dot11DecryptRsna4WHandshake(
                 }
                 memcpy(eapol, eapol_raw, tot_len);
-                /* From IEEE 802.11-2016 12.7.2 EAPOL-Key frames */
-                if (eapol_parsed->key_version == 0 || eapol_parsed->key_version == 3 ||
-                    eapol_parsed->key_version == DOT11DECRYPT_WPA_KEY_VER_AES_CCMP)
-                {
-                    /* PTK derivation is based on Authentication Key Management Type */
+                if (eapol_parsed->key_version == 0) {
+                   /* PTK derivation is based on Authentication Key Management Type */
                     akm = eapol_parsed->akm;
                     cipher = eapol_parsed->cipher;
                     group_cipher = eapol_parsed->group_cipher;
@@ -1600,9 +1597,11 @@ Dot11DecryptRsna4WHandshake(
                     akm = 2;
                     cipher = 2;
                     group_cipher = 2;
-                } else {
-                    DEBUG_PRINT_LINE("EAPOL key_version not supported", DEBUG_LEVEL_3);
-                    return DOT11DECRYPT_RET_NO_VALID_HANDSHAKE;
+                } else if (eapol_parsed->key_version  == DOT11DECRYPT_WPA_KEY_VER_AES_CCMP) {
+                     /* CCMP-128 */
+                    akm = eapol_parsed->akm;
+                    cipher = eapol_parsed->cipher;
+                    group_cipher = eapol_parsed->group_cipher;
                 }
                 /* derive the PTK from the BSSID, STA MAC, PMK, SNonce, ANonce */

```

</div></details>
<details><summary><strong>wireshark_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|5|1|0|2|1|2|
<p><strong>At epan/print.c</strong></p>

```patch
@@ -1367,10 +1367,8 @@ ek_write_attr(GSList *attr_instances, write_json_data *pdata)
                 && !ek_check_protocolfilter(pdata->filter, fi->hfinfo->abbrev)) {
                 /* print dummy field */
-                json_dumper_begin_object(pdata->dumper);
                 json_dumper_set_member_name(pdata->dumper, "filtered");
                 json_dumper_value_string(pdata->dumper, fi->hfinfo->abbrev);
-                json_dumper_end_object(pdata->dumper);
             } else {
                 ek_write_field_value(fi, pdata);
             }

```

</div></details>
<details><summary><strong>wireshark_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|wireshark|6|1|3|10|1|13|
<p><strong>At epan/wslua/wslua_byte_array.c</strong></p>

```patch
@@ -259,20 +259,13 @@ WSLUA_METHOD ByteArray_base64_decode(lua_State* L) {
     ByteArray ba = checkByteArray(L,1);
     ByteArray ba2;
     gchar *data;
-    gsize len = ba->len;
-
-    if ((len % 4) != 0) {
-        len += 4 - (len % 4);
-    }
+    gsize len;
     ba2 = g_byte_array_new();
     if (ba->len > 1) {
-        data = (gchar*)g_malloc(len + 1);
+        data = (gchar*)g_malloc(ba->len + 1);
         memcpy(data, ba->data, ba->len);
-        if (len > ba->len) {
-            memcpy(data + ba->len, "====", len - ba->len);
-        }
-        data[len] = '\0';
+        data[ba->len] = '\0';
         g_base64_decode_inplace(data, &len);
         g_byte_array_append(ba2, data, (int)len);

```

</div></details>
<details><summary><strong>xbps_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|xbps|1|1|0|8|1|8|
<p><strong>At lib/transaction_files.c</strong></p>

```patch
@@ -445,14 +445,6 @@ collect_file(struct xbps_handle *xhp, const char *file, size_t size,
 			 * Multiple packages removing the same directory.
 			 * Record the last package to remove this directory.
 			 */
-			if (idx < item->old.index || item->old.preserve)
-				return 0;
-			item->old.pkgname = pkgname;
-			item->old.pkgver = pkgver;
-			item->old.index = idx;
-			item->old.preserve = preserve;
-			item->old.update = update;
-			item->old.removepkg = removepkg;
 			return 0;
 		} else {
 			/*

```

</div></details>
<details><summary><strong>xbps_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|xbps|2|1|3|2|3|5|
<p><strong>At lib/repo.c</strong></p>

```patch
@@ -156,6 +156,7 @@ repo_open_local(struct xbps_repo *repo, const char *repofile)
 		xbps_dbg_printf(repo->xhp,
 		    "[repo] `%s' failed to open repodata archive %s\n",
 		    repofile, strerror(rv));
+		xbps_repo_close(repo);
 		return false;
 	}
 	if ((repo->idx = repo_get_dict(repo)) == NULL) {
@@ -163,6 +164,7 @@ repo_open_local(struct xbps_repo *repo, const char *repofile)
 		    " index on archive, removing file.\n", repofile);
 		/* broken archive, remove it */
 		(void)unlink(repofile);
+		xbps_repo_close(repo);
 		return false;
 	}
 	xbps_dictionary_make_immutable(repo->idx);
@@ -366,8 +368,7 @@ xbps_repo_open(struct xbps_handle *xhp, const char *url)
 void
 xbps_repo_close(struct xbps_repo *repo)
 {
-	if (!repo)
-		return;
+	assert(repo);
 	if (repo->ar != NULL)
 		archive_read_finish(repo->ar);

```

</div></details>
<details><summary><strong>xbps_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|xbps|3|1|3|2|1|5|
<p><strong>At lib/transaction_check_revdeps.c</strong></p>

```patch
@@ -174,8 +174,9 @@ xbps_transaction_check_revdeps(struct xbps_handle *xhp, xbps_array_t pkgs)
 			}
 			if ((revpkgd = xbps_find_pkg_in_array(pkgs, pkgname, 0))) {
-				if (xbps_transaction_pkg_type(revpkgd) == XBPS_TRANS_REMOVE)
-					continue;
+				ttype = xbps_transaction_pkg_type(revpkgd);
+				if (ttype == XBPS_TRANS_REMOVE)
+					revpkgd = NULL;
 			}
 			if (revpkgd == NULL)
 				revpkgd = xbps_pkgdb_get_pkg(xhp, curpkgver);

```

</div></details>
<details><summary><strong>xbps_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|xbps|4|1|1|1|2|2|
<p><strong>At lib/package_orphans.c</strong></p>

```patch
@@ -156,6 +156,7 @@ xbps_find_pkg_orphans(struct xbps_handle *xhp, xbps_array_t orphans_user)
 		xbps_dictionary_t pkgd;
 		const char *pkgver = NULL;
 		unsigned int cnt = 0, reqbycnt = 0;
+		bool automatic = false;
 		pkgd = xbps_array_get(array, i);
 		xbps_dictionary_get_cstring_nocopy(pkgd, "pkgver", &pkgver);
@@ -169,7 +170,6 @@ xbps_find_pkg_orphans(struct xbps_handle *xhp, xbps_array_t orphans_user)
 			xbps_array_t reqby;
 			xbps_dictionary_t deppkgd;
 			const char *deppkgver = NULL;
-			bool automatic = false;
 			cnt = 0;
 			xbps_array_get_cstring_nocopy(rdeps, x, &deppkgver);

```

</div></details>
<details><summary><strong>xbps_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|xbps|5|1|0|4|1|4|
<p><strong>At lib/transaction_revdeps.c</strong></p>

```patch
@@ -238,10 +238,6 @@ xbps_transaction_revdeps(struct xbps_handle *xhp, xbps_array_t pkgs)
 			 * if a new version of this conflicting package
 			 * is in the transaction.
 			 */
-			if (xbps_find_pkg_in_array(pkgs, pkgname, "update")) {
-				free(pkgname);
-				continue;
-			}
 			free(pkgname);
 			broken_pkg(mdeps, curpkgver, pkgver, tract);
 		}

```

</div></details>
<details><summary><strong>yaml_cpp_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|1|1|0|1|1|1|
<p><strong>At src/singledocparser.cpp</strong></p>

```patch
@@ -48,7 +48,6 @@ void SingleDocParser::HandleDocument(EventHandler& eventHandler) {
 }
 void SingleDocParser::HandleNode(EventHandler& eventHandler) {
-  DepthGuard<2000> depthguard(depth, m_scanner.mark(), ErrorMsg::BAD_FILE);
   // an empty node *is* a possibility
   if (m_scanner.empty()) {

```

</div></details>
<details><summary><strong>yaml_cpp_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|2|1|0|2|1|2|
<p><strong>At src/emitter.cpp</strong></p>

```patch
@@ -585,8 +585,6 @@ void Emitter::BlockMapPrepareLongKeyValue(EmitterNodeType::value child) {
       break;
     case EmitterNodeType::BlockSeq:
     case EmitterNodeType::BlockMap:
-      if (m_pState->HasBegunContent())
-        m_stream << "\n";
       SpaceOrIndentTo(true, curIndent + 1);
       break;
   }

```

</div></details>
<details><summary><strong>yaml_cpp_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|3|1|3|6|1|9|
<p><strong>At src/singledocparser.cpp</strong></p>

```patch
@@ -90,17 +90,14 @@ void SingleDocParser::HandleNode(EventHandler& eventHandler) {
   const Token& token = m_scanner.peek();
-  // add non-specific tags
-  if (tag.empty())
-    tag = (token.type == Token::NON_PLAIN_SCALAR ? "!" : "?");
-  
-  if (token.type == Token::PLAIN_SCALAR 
-      && tag.compare("?") == 0 && IsNullString(token.value)) {
+  if (token.type == Token::PLAIN_SCALAR && IsNullString(token.value)) {
     eventHandler.OnNull(mark, anchor);
     m_scanner.pop();
     return;
   }
+  if (tag.empty())
+    tag = (token.type == Token::NON_PLAIN_SCALAR ? "!" : "?");
   // now split based on what kind of node we should be
   switch (token.type) {
     case Token::PLAIN_SCALAR:

```

</div></details>
<details><summary><strong>yaml_cpp_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|4|1|0|4|2|4|
<p><strong>At include/yaml-cpp/node/impl.h</strong></p>

```patch
@@ -110,8 +110,6 @@ struct as_if<std::string, S> {
   const Node& node;
   std::string operator()(const S& fallback) const {
-    if (node.Type() == NodeType::Null)
-      return "null";
     if (node.Type() != NodeType::Scalar)
       return fallback;
     return node.Scalar();
@@ -140,8 +138,6 @@ struct as_if<std::string, void> {
   const Node& node;
   std::string operator()() const {
-    if (node.Type() == NodeType::Null)
-      return "null";
     if (node.Type() != NodeType::Scalar)
       throw TypedBadConversion<std::string>(node.Mark());
     return node.Scalar();

```

</div></details>
<details><summary><strong>yaml_cpp_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|5|1|1|1|1|2|
<p><strong>At src/emitter.cpp</strong></p>

```patch
@@ -708,7 +708,7 @@ Emitter& Emitter::Write(const std::string& str) {
       Utils::ComputeStringFormat(str, m_pState->GetStringFormat(),
                                  m_pState->CurGroupFlowType(), stringEscaping == StringEscaping::NonAscii);
-  if (strFormat == StringFormat::Literal || str.size() > 1024)
+  if (strFormat == StringFormat::Literal)
     m_pState->SetMapKeyFormat(YAML::LongKey, FmtScope::Local);
   PrepareNode(EmitterNodeType::Scalar);

```

</div></details>
<details><summary><strong>yaml_cpp_6</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|6|1|1|1|1|2|
<p><strong>At src/scanscalar.cpp</strong></p>

```patch
@@ -204,7 +204,7 @@ std::string ScanScalar(Stream& INPUT, ScanScalarParams& params) {
   // post-processing
   if (params.trimTrailingSpaces) {
-    std::size_t pos = scalar.find_last_not_of(" \t");
+    std::size_t pos = scalar.find_last_not_of(' ');
     if (lastEscapedChar != std::string::npos) {
       if (pos < lastEscapedChar || pos == std::string::npos) {
         pos = lastEscapedChar;

```

</div></details>
<details><summary><strong>yaml_cpp_7</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|7|1|1|5|1|6|
<p><strong>At src/emitter.cpp</strong></p>

```patch
@@ -249,12 +249,8 @@ void Emitter::EmitEndMap() {
     if (m_stream.comment())
       m_stream << "\n";
     m_stream << IndentTo(m_pState->CurIndent());
-    if (originalType == FlowType::Block) {
+    if (m_pState->CurGroupChildCount() == 0)
       m_stream << "{";
-    } else {
-      if (m_pState->CurGroupChildCount() == 0 && !m_pState->HasBegunNode())
-        m_stream << "{";
-    }
     m_stream << "}";
   }

```

</div></details>
<details><summary><strong>yaml_cpp_8</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|8|1|2|2|1|4|
<p><strong>At src/emitterutils.cpp</strong></p>

```patch
@@ -366,13 +366,13 @@ bool WriteDoubleQuotedString(ostream_wrapper& out, const std::string& str,
 bool WriteLiteralString(ostream_wrapper& out, const std::string& str,
                         std::size_t indent) {
   out << "|\n";
+  out << IndentTo(indent);
   int codePoint;
   for (std::string::const_iterator i = str.begin();
        GetNextCodePointAndAdvance(codePoint, i, str.end());) {
     if (codePoint == '\n') {
-      out << "\n";
+      out << "\n" << IndentTo(indent);
     } else {
-      out<< IndentTo(indent);
       WriteCodePoint(out, codePoint);
     }
   }

```

</div></details>
<details><summary><strong>yaml_cpp_9</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|9|1|1|1|1|2|
<p><strong>At src/exp.h</strong></p>

```patch
@@ -37,7 +37,7 @@ inline const RegEx& Blank() {
   return e;
 }
 inline const RegEx& Break() {
-  static const RegEx e = RegEx('\n') | RegEx("\r");
+  static const RegEx e = RegEx('\n') | RegEx("\r\n");
   return e;
 }
 inline const RegEx& BlankOrBreak() {

```

</div></details>
<details><summary><strong>yaml_cpp_10</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yaml_cpp|10|1|0|5|1|5|
<p><strong>At src/singledocparser.cpp</strong></p>

```patch
@@ -79,11 +79,6 @@ void SingleDocParser::HandleNode(EventHandler& eventHandler) {
   if (!anchor_name.empty())
     eventHandler.OnAnchor(mark, anchor_name);
-  // after parsing properties, an empty node is again a possibility
-  if (m_scanner.empty()) {
-    eventHandler.OnNull(mark, anchor);
-    return;
-  }
   const Token& token = m_scanner.peek();

```

</div></details>
<details><summary><strong>yara_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yara|1|1|1|1|1|2|
<p><strong>At libyara/parser.c</strong></p>

```patch
@@ -730,7 +730,7 @@ int yr_parser_reduce_rule_declaration_phase_1(
       yr_hash_table_lookup(
         compiler->objects_table,
         identifier,
-        NULL) != NULL)
+        compiler->current_namespace->name) != NULL)
   {
     // A rule or variable with the same identifier already exists, return the
     // appropriate error.

```

</div></details>
<details><summary><strong>yara_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yara|2|1|1|3|1|4|
<p><strong>At libyara/scan.c</strong></p>

```patch
@@ -196,9 +196,7 @@ static int _yr_scan_wicompare(
   if (data_size < string_length * 2)
     return 0;
-  while (i < string_length &&
-         yr_lowercase[*s1] == yr_lowercase[*s2] &&
-         *(s1 + 1) == 0x00)
+  while (i < string_length && yr_lowercase[*s1] == yr_lowercase[*s2])
   {
     s1+=2;
     s2++;

```

</div></details>
<details><summary><strong>yara_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yara|3|1|0|1|1|1|
<p><strong>At libyara/atoms.c</strong></p>

```patch
@@ -1072,7 +1072,6 @@ static int _yr_atoms_extract_from_re(
                 best_atom_re_nodes[i] = recent_re_nodes[i + shift];
               }
-              best_atom.length = atom.length;
               best_quality = quality;
             }

```

</div></details>
<details><summary><strong>yara_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yara|4|2|4|5|2|9|
<p><strong>At libyara/include/yara/globals.h</strong></p>

```patch
@@ -30,14 +30,13 @@ SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
 #ifndef YR_GLOBALS_H
 #define YR_GLOBALS_H
-#include <inttypes.h>
 #include <yara/threading.h>
 // Pre-computed tables for quickly converting a character to lowercase or to
 // its alternative case (uppercase if it is a lowercase and vice versa). This
 // tables are initialized by yr_initialize.
-extern uint8_t yr_lowercase[256];
-extern uint8_t yr_altercase[256];
+extern char yr_lowercase[256];
+extern char yr_altercase[256];
 extern YR_THREAD_STORAGE_KEY yr_tidx_key;
 extern YR_THREAD_STORAGE_KEY yr_recovery_state_key;

```
<p><strong>At libyara/libyara.c</strong></p>

```patch
@@ -72,8 +72,8 @@ static struct yr_config_var
 // Global variables. See globals.h for their descriptions.
-uint8_t yr_lowercase[256];
-uint8_t yr_altercase[256];
+char yr_lowercase[256];
+char yr_altercase[256];
 #if defined(HAVE_LIBCRYPTO) && OPENSSL_VERSION_NUMBER < 0x10100000L

```

</div></details>
<details><summary><strong>yara_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|yara|5|2|20|4|3|24|
<p><strong>At libyara/parser.c</strong></p>

```patch
@@ -853,6 +853,10 @@ int yr_parser_reduce_rule_declaration_phase_1(
   YR_FIXUP *fixup;
   YR_COMPILER* compiler = yyget_extra(yyscanner);
+  // We are starting to parse a rule, set current_rule_idx accordingly.
+  compiler->current_rule_idx = compiler->next_rule_idx;
+  compiler->next_rule_idx++;
+
   YR_NAMESPACE* ns = (YR_NAMESPACE*) yr_arena_get_ptr(
       compiler->arena,
       YR_NAMESPACES_TABLE,
@@ -903,10 +907,6 @@ int yr_parser_reduce_rule_declaration_phase_1(
   YR_ARENA_REF jmp_offset_ref;
-  // We are starting to parse a new rule, set current_rule_idx accordingly.
-  compiler->current_rule_idx = compiler->next_rule_idx;
-  compiler->next_rule_idx++;
-
   // The OP_INIT_RULE instruction behaves like a jump. When the rule is disabled
   // it skips over the rule's code and go straight to the next rule's code. The
   // jmp_offset_ref variable points to the jump's offset. The offset is set to 0

```
<p><strong>At tests/test-rules.c</strong></p>

```patch
@@ -2801,8 +2801,24 @@ void test_performance_warnings()
 }
+static struct sigaction dpp_gcov_sigaction;
+static struct sigaction dpp_orig_sigaction;
+void dpp_sighandler(int signum) {
+#ifdef DPP_ENABLE_GCOV
+  __gcov_flush();
+#endif
+  sigaction(SIGABRT, &dpp_orig_sigaction, NULL);
+  raise(SIGABRT);
+}
+
 int main(int argc, char** argv)
 {
+  {
+    dpp_gcov_sigaction.sa_handler = dpp_sighandler;
+    sigemptyset(&dpp_gcov_sigaction.sa_mask);
+    dpp_gcov_sigaction.sa_flags = 0;
+    sigaction(SIGABRT, &dpp_gcov_sigaction, &dpp_orig_sigaction);
+  }
   char *top_srcdir = getenv("TOP_SRCDIR");
   if (top_srcdir)
     chdir(top_srcdir);

```

</div></details>
<details><summary><strong>zsh_1</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|zsh|1|1|1|1|1|2|
<p><strong>At Src/exec.c</strong></p>

```patch
@@ -4622,7 +4622,7 @@ getoutput(char *cmd, int qt)
     char *s;
     int onc = nocomments;
-    nocomments = (interact && !sourcelevel && unset(INTERACTIVECOMMENTS));
+    nocomments = (interact && unset(INTERACTIVECOMMENTS));
     prog = parse_string(cmd, 0);
     nocomments = onc;

```

</div></details>
<details><summary><strong>zsh_2</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|zsh|2|1|1|21|2|22|
<p><strong>At Src/Zle/zle_keymap.c</strong></p>

```patch
@@ -155,7 +155,7 @@ createkeymapnamtab(void)
     keymapnamtab = newhashtable(7, "keymapnamtab", NULL);
     keymapnamtab->hash        = hasher;
-    keymapnamtab->emptytable  = emptykeymapnamtab;
+    keymapnamtab->emptytable  = emptyhashtable;
     keymapnamtab->filltable   = NULL;
     keymapnamtab->cmpnodes    = strcmp;
     keymapnamtab->addnode     = addhashnode;
@@ -178,26 +178,6 @@ makekeymapnamnode(Keymap keymap)
     return kmn;
 }
-/**/
-static void
-emptykeymapnamtab(HashTable ht)
-{
-    struct hashnode *hn, *hp;
-    int i;
-
-    for (i = 0; i < ht->hsize; i++) {
-	for (hn = ht->nodes[i]; hn;) {
-	    KeymapName kmn = (KeymapName) hn;
-	    hp = hn->next;
-	    zsfree(kmn->nam);
-	    unrefkeymap(kmn->keymap);
-	    zfree(kmn, sizeof(*kmn));
-	    hn = hp;
-	}
-	ht->nodes[i] = NULL;
-    }
-    ht->ct = 0;
-}
 /*
  * Reference a keymap from a keymapname.

```

</div></details>
<details><summary><strong>zsh_3</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|zsh|3|1|1|1|1|2|
<p><strong>At Src/parse.c</strong></p>

```patch
@@ -2509,7 +2509,7 @@ par_cond_2(void)
 	 * In "test" compatibility mode, "! -a ..." and "! -o ..."
 	 * are treated as "[string] [and] ..." and "[string] [or] ...".
 	 */
-	if (!(n_testargs > 2 && (check_cond(*testargs, "a") ||
+	if (!(n_testargs > 1 && (check_cond(*testargs, "a") ||
 				 check_cond(*testargs, "o"))))
 	{
 	    condlex();

```

</div></details>
<details><summary><strong>zsh_4</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|zsh|4|1|5|7|1|12|
<p><strong>At Src/subst.c</strong></p>

```patch
@@ -3362,15 +3362,13 @@ colonsubscript:
 		    return NULL;
 		}
 		if (*check_offset2) {
-		    char *nextp;
 		    check_offset = check_colon_subscript(check_offset2 + 1,
-							 &nextp);
+							 &check_offset2);
+		    if (*check_offset2 && *check_offset2 != ':') {
+			zerr("invalid length: %s", check_offset);
+			return NULL;
+		    }
 		    if (check_offset) {
-			check_offset2 = nextp;
-			if (*check_offset2 && *check_offset2 != ':') {
-			    zerr("invalid length: %s", check_offset);
-			    return NULL;
-			}
 			length = mathevali(check_offset);
 			length_set = 1;
 			if (errflag)

```

</div></details>
<details><summary><strong>zsh_5</strong></summary><div markdown="1">

|Project|BugID|Files|LinesAdd|LinesDel|Methods|LinesMod|
|--|--|--|--|--|--|--|
|zsh|5|1|1|2|1|3|
<p><strong>At Src/Modules/zutil.c</strong></p>

```patch
@@ -200,8 +200,7 @@ printstylenode(HashNode hn, int printflags)
 	else {
 	    printf("zstyle %s", (p->eval ? "-e " : ""));
 	    quotedzputs(p->pat, stdout);
-	    putchar(' ');
-	    quotedzputs(s->node.nam, stdout);
+	    printf(" %s", s->node.nam);
 	}
 	for (v = p->vals; *v; v++) {
 	    putchar(' ');

```

</div></details>