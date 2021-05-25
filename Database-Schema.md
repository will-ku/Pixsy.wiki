% Please add the following required packages to your document preamble:
% \usepackage[table,xcdraw]{xcolor}
% If you use beamer only pass "xcolor=table" option, i.e. \documentclass[xcolor=table]{beamer}
\begin{table}[]
\begin{tabular}{lllll}
\multicolumn{1}{c}{{\color[HTML]{24292E} \textbf{Column}}} & \multicolumn{1}{c}{{\color[HTML]{24292E} \textbf{Data Type}}} & \multicolumn{1}{c}{{\color[HTML]{24292E} \textbf{Details}}} &  &  \\
{\color[HTML]{24292E} id}                                  & {\color[HTML]{24292E} integer}                                & {\color[HTML]{24292E} not null}                             &  &  \\
{\color[HTML]{24292E} name}                                & {\color[HTML]{24292E} string}                                 & {\color[HTML]{24292E} not null}                             &  &  \\
{\color[HTML]{24292E} email}                               & {\color[HTML]{24292E} string}                                 & {\color[HTML]{24292E} not null, indexed, unique}            &  &  \\
{\color[HTML]{24292E} password\_digest}                    & {\color[HTML]{24292E} string}                                 & {\color[HTML]{24292E} not null}                             &  &  \\
{\color[HTML]{24292E} session\_token}                      & {\color[HTML]{24292E} string}                                 & {\color[HTML]{24292E} not null, unique, indexed}            &  &  \\
{\color[HTML]{24292E} created\_at}                         & {\color[HTML]{24292E} datetime}                               & {\color[HTML]{24292E} not null}                             &  &  \\
{\color[HTML]{24292E} updated\_at}                         & {\color[HTML]{24292E} datetime}                               & {\color[HTML]{24292E} not null}                             &  & 
\end{tabular}
\end{table}