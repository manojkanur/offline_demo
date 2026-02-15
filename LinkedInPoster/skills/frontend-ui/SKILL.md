# Frontend UI Skill - Premium & Stylish Components

## Purpose
Build stunning, unique, and modern UI using best-in-class React component libraries and animation frameworks.

## Primary Stack (Choose One)

### Option 1: Chakra UI + Framer Motion (Recommended)
```bash
npm install @chakra-ui/react @emotion/react @emotion/styled framer-motion
```

### Option 2: Mantine + Framer Motion
```bash
npm install @mantine/core @mantine/hooks @mantine/form framer-motion
```

### Option 3: Shadcn/ui + Framer Motion
```bash
npx shadcn-ui@latest init
npm install framer-motion
```

---

## 🎨 21st.dev Components Integration

21st.dev provides premium animated components. Use as inspiration or install directly.

### Popular Components to Replicate:
- Animated Cards with hover effects
- Gradient Buttons
- Glassmorphism containers
- Text reveal animations
- Magnetic buttons
- Spotlight effects

### Example - Glassmorphism Card:
```tsx
import { motion } from 'framer-motion';

export function GlassCard({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      whileHover={{ scale: 1.02, y: -5 }}
      transition={{ duration: 0.3 }}
      className="
        relative p-6 rounded-2xl
        bg-white/10 backdrop-blur-lg
        border border-white/20
        shadow-xl shadow-black/5
      "
    >
      {children}
    </motion.div>
  );
}
```

---

## 🎬 Motion.dev (Framer Motion) Patterns

### Setup
```tsx
import { motion, AnimatePresence } from 'framer-motion';
```

### Page Transition
```tsx
const pageVariants = {
  initial: { opacity: 0, x: -20 },
  animate: { opacity: 1, x: 0 },
  exit: { opacity: 0, x: 20 }
};

export function PageWrapper({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      variants={pageVariants}
      initial="initial"
      animate="animate"
      exit="exit"
      transition={{ duration: 0.3 }}
    >
      {children}
    </motion.div>
  );
}
```

### Stagger Children Animation
```tsx
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: {
      staggerChildren: 0.1
    }
  }
};

const itemVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 }
};

export function StaggerList({ items }: { items: string[] }) {
  return (
    <motion.ul variants={containerVariants} initial="hidden" animate="visible">
      {items.map((item, i) => (
        <motion.li key={i} variants={itemVariants}>
          {item}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

### Magnetic Button
```tsx
import { motion, useMotionValue, useSpring, useTransform } from 'framer-motion';

export function MagneticButton({ children }: { children: React.ReactNode }) {
  const x = useMotionValue(0);
  const y = useMotionValue(0);

  const springConfig = { damping: 15, stiffness: 150 };
  const xSpring = useSpring(x, springConfig);
  const ySpring = useSpring(y, springConfig);

  const handleMouse = (e: React.MouseEvent<HTMLButtonElement>) => {
    const rect = e.currentTarget.getBoundingClientRect();
    const centerX = rect.left + rect.width / 2;
    const centerY = rect.top + rect.height / 2;
    x.set((e.clientX - centerX) * 0.3);
    y.set((e.clientY - centerY) * 0.3);
  };

  const handleMouseLeave = () => {
    x.set(0);
    y.set(0);
  };

  return (
    <motion.button
      style={{ x: xSpring, y: ySpring }}
      onMouseMove={handleMouse}
      onMouseLeave={handleMouseLeave}
      whileTap={{ scale: 0.95 }}
      className="px-6 py-3 bg-gradient-to-r from-purple-500 to-pink-500 rounded-full text-white font-medium"
    >
      {children}
    </motion.button>
  );
}
```

### Text Reveal Animation
```tsx
export function TextReveal({ text }: { text: string }) {
  const words = text.split(' ');

  return (
    <motion.h1 className="text-4xl font-bold">
      {words.map((word, i) => (
        <motion.span
          key={i}
          initial={{ opacity: 0, y: 50 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ delay: i * 0.1, duration: 0.5 }}
          className="inline-block mr-2"
        >
          {word}
        </motion.span>
      ))}
    </motion.h1>
  );
}
```

---

## 💜 Chakra UI Patterns

### Setup
```tsx
// main.tsx
import { ChakraProvider, extendTheme } from '@chakra-ui/react';

const theme = extendTheme({
  colors: {
    brand: {
      50: '#f5e6ff',
      100: '#dbb8ff',
      500: '#9b4dff',
      600: '#7b2ddf',
      900: '#3b0080',
    },
  },
  fonts: {
    heading: `'Inter', sans-serif`,
    body: `'Inter', sans-serif`,
  },
});

<ChakraProvider theme={theme}>
  <App />
</ChakraProvider>
```

### Premium Card Component
```tsx
import { Box, Heading, Text, VStack, HStack, Avatar, Badge } from '@chakra-ui/react';
import { motion } from 'framer-motion';

const MotionBox = motion(Box);

export function PremiumCard({ title, description, author, tag }: Props) {
  return (
    <MotionBox
      whileHover={{ y: -8, boxShadow: '0 20px 40px rgba(0,0,0,0.1)' }}
      p={6}
      bg="white"
      borderRadius="2xl"
      border="1px solid"
      borderColor="gray.100"
      transition={{ duration: 0.2 }}
    >
      <VStack align="start" spacing={4}>
        <Badge colorScheme="purple" borderRadius="full" px={3}>
          {tag}
        </Badge>
        <Heading size="md">{title}</Heading>
        <Text color="gray.600">{description}</Text>
        <HStack>
          <Avatar size="sm" name={author} />
          <Text fontSize="sm" color="gray.500">{author}</Text>
        </HStack>
      </VStack>
    </MotionBox>
  );
}
```

### Gradient Button
```tsx
import { Button } from '@chakra-ui/react';

export function GradientButton({ children, ...props }) {
  return (
    <Button
      bgGradient="linear(to-r, purple.500, pink.500)"
      color="white"
      _hover={{
        bgGradient: 'linear(to-r, purple.600, pink.600)',
        transform: 'translateY(-2px)',
        boxShadow: 'lg',
      }}
      _active={{
        transform: 'translateY(0)',
      }}
      transition="all 0.2s"
      {...props}
    >
      {children}
    </Button>
  );
}
```

---

## 🔵 Mantine Patterns

### Setup
```tsx
// main.tsx
import { MantineProvider, createTheme } from '@mantine/core';
import '@mantine/core/styles.css';

const theme = createTheme({
  primaryColor: 'violet',
  fontFamily: 'Inter, sans-serif',
  radius: { default: 'md' },
});

<MantineProvider theme={theme}>
  <App />
</MantineProvider>
```

### Spotlight Card
```tsx
import { Card, Text, Badge, Group, Image } from '@mantine/core';
import { motion } from 'framer-motion';

export function SpotlightCard({ image, title, category, description }) {
  return (
    <motion.div whileHover={{ scale: 1.02 }} transition={{ duration: 0.2 }}>
      <Card shadow="sm" padding="lg" radius="md" withBorder>
        <Card.Section>
          <Image src={image} height={160} alt={title} />
        </Card.Section>

        <Group justify="space-between" mt="md" mb="xs">
          <Text fw={500}>{title}</Text>
          <Badge color="violet">{category}</Badge>
        </Group>

        <Text size="sm" c="dimmed">{description}</Text>
      </Card>
    </motion.div>
  );
}
```

---

## 🌈 Design Patterns for Unique UI

### 1. Glassmorphism
```css
.glass {
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 16px;
}
```

### 2. Neumorphism
```css
.neumorphic {
  background: #e0e5ec;
  border-radius: 20px;
  box-shadow: 
    8px 8px 16px #b8bcc2,
    -8px -8px 16px #ffffff;
}
```

### 3. Gradient Mesh Background
```tsx
export function MeshBackground() {
  return (
    <div className="fixed inset-0 -z-10">
      <div className="absolute inset-0 bg-gradient-to-br from-purple-100 via-white to-pink-100" />
      <div className="absolute top-0 left-1/4 w-96 h-96 bg-purple-300 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob" />
      <div className="absolute top-0 right-1/4 w-96 h-96 bg-yellow-300 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob animation-delay-2000" />
      <div className="absolute bottom-0 left-1/2 w-96 h-96 bg-pink-300 rounded-full mix-blend-multiply filter blur-3xl opacity-30 animate-blob animation-delay-4000" />
    </div>
  );
}
```

### 4. Animated Gradient Border
```tsx
export function GradientBorderCard({ children }) {
  return (
    <div className="relative p-[2px] rounded-2xl bg-gradient-to-r from-purple-500 via-pink-500 to-orange-500 animate-gradient-x">
      <div className="bg-white rounded-2xl p-6">
        {children}
      </div>
    </div>
  );
}
```

---

## 📦 Recommended Component Combinations

### For SaaS Dashboard:
```
Chakra UI + Framer Motion + Recharts
- Clean, professional look
- Great form components
- Smooth animations
```

### For Creative/Portfolio:
```
Tailwind + Framer Motion + 21st.dev inspired
- Unique, custom designs
- Heavy animations
- Glassmorphism effects
```

### For Enterprise:
```
Mantine + Framer Motion
- Comprehensive components
- Great data tables
- Form validation built-in
```

### For Rapid Prototyping:
```
Shadcn/ui + Tailwind + Framer Motion
- Copy-paste components
- Full customization
- Modern aesthetic
```

---

## 🎯 Best Practices

### DO:
- Use motion for micro-interactions (hover, tap, focus)
- Keep animations under 300ms for UI feedback
- Use stagger for lists
- Add spring physics for natural feel
- Use CSS variables for theme consistency

### DON'T:
- Over-animate everything
- Use animations that block user interaction
- Mix too many UI libraries
- Ignore reduced-motion preferences

### Accessibility
```tsx
// Respect user preferences
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

<motion.div
  animate={{ opacity: 1 }}
  transition={{ duration: prefersReducedMotion ? 0 : 0.3 }}
/>
```

---

## 🔗 Resources

- 21st.dev: https://21st.dev/community/components/popular
- Motion.dev: https://motion.dev
- Chakra UI: https://chakra-ui.com
- Mantine: https://mantine.dev
- Shadcn/ui: https://ui.shadcn.com
- Aceternity UI: https://ui.aceternity.com
- Magic UI: https://magicui.design
