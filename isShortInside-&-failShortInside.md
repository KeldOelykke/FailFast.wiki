[ShortInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/shorts/ShortInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		short valueA = 123;
		short valueMin = 122;
		short valueMax = 124;
		try
		{
			if(checker.isShortInside(this, valueA, valueMin, valueMax))
			{
				failer.failShortInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailMessage() {
		short valueA = 123;
		short valueMin = 124;
		short valueMax = 122;
		try
		{
			if(checker.isShortInside(this, valueA, valueMin, valueMax))
			{
				failer.failShortInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test
	public void testComparableInsideNoFail() {
		short valueA = 1241;
		short valueMin = 123;
		short valueMax = 124;
		if(checker.isShortInside(this, valueA, valueMin, valueMax))
		{
			failer.failShortInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		short valueA = Short.MIN_VALUE;
		short valueMin = valueA;
		short valueMax = valueA;
		try
		{
			if(checker.isShortInside(this, valueA, valueMin, valueMax))
			{
				failer.failShortInside(this, "valueA");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;

		}
	}
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMax() {
		short valueA = Short.MAX_VALUE;
		short valueMin = valueA;
		short valueMax = valueA;
		try
		{
			if(checker.isShortInside(this, valueA, valueMin, valueMax))
			{
				failer.failShortInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}
	
	@Test(expected=FailFastException.class)
	public void testShortInsideFailMinusZeroVsZero() {
		short valueA = -0;
		short valueMin = 0;
		short valueMax = 0;
		try
		{
			if(checker.isShortInside(this, valueA, valueMin, valueMax))
			{
				failer.failShortInside(this, "valueA", "Extra info goes here");
			}
		}
		catch(FailFastException failFastException)
		{
			assertEquals("Expected registered exception in failer", failFastException, failer.getFailFastExceptionOrNull());
			System.out.println(failFastException.getMessage());
			throw failFastException;
		}
	}

***

*ShortInsideTest.testComparableInsideFailNoMessage: Short 'valueA'(123) is inside Short range [122;124].*

*ShortInsideTest.testComparableInsideFailComparableMax: Short 'valueA'(32767) is inside Short range [32767;32767]. Extra info goes here.*

*ShortInsideTest.testComparableInsideFailComparableMin: Short 'valueA'(-32768) is inside Short range [-32768;-32768].*

*ShortInsideTest.testComparableInsideFailMessage: Short 'valueA'(123) is inside Short range [124;122]. Extra info goes here.*

*ShortInsideTest.testShortInsideFailMinusZeroVsZero: Short 'valueA'(0) is inside Short range [0;0]. Extra info goes here.*