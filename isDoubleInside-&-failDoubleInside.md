[DoubleInsideTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/objects/doubles/DoubleInsideTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailNoMessage() {
		double valueA = 0.123d;
		double valueMin = 0.122d;
		double valueMax = 0.124d;
		try
		{
			if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleInside(this, "valueA");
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
		double valueA = 0.123d;
		double valueMin = 0.124d;
		double valueMax = 0.122d;
		try
		{
			if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleInside(this, "valueA", "Extra info goes here");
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
		double valueA = 0.1241d;
		double valueMin = 0.123d;
		double valueMax = 0.124d;
		if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
		{
			failer.failDoubleInside(this, "valueA");
		}
		assertTrue("Expected valueA & valueMin to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

	
	// 4th - corner cases
	
	@Test(expected=FailFastException.class)
	public void testComparableInsideFailComparableMin() {
		double valueA = Double.MIN_VALUE;
		double valueMin = valueA;
		double valueMax = valueA;
		try
		{
			if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleInside(this, "valueA");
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
		double valueA = Double.MAX_VALUE;
		double valueMin = valueA;
		double valueMax = valueA;
		try
		{
			if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleInside(this, "valueA", "Extra info goes here");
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
	public void testComparableInsideNoFailMinusZeroVsZero() {
		double valueA = -0d;
		double valueMin = 0d;
		double valueMax = 0d;
		{
			if(checker.isDoubleInside(this, valueA, valueMin, valueMax))
			{
				failer.failDoubleInside(this, "valueA", "Extra info goes here");
			}
		}
		assertTrue("Expected to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*DoubleInsideTest.testComparableInsideFailNoMessage: Double 'valueA'(0.123) is inside Double range [0.122;0.124].*

*DoubleInsideTest.testComparableInsideFailComparableMax: Double 'valueA'(1.7976931348623157E308) is inside Double range [1.7976931348623157E308;1.7976931348623157E308]. Extra info goes here.*

*DoubleInsideTest.testComparableInsideFailComparableMin: Double 'valueA'(4.9E-324) is inside Double range [4.9E-324;4.9E-324].*

*DoubleInsideTest.testComparableInsideFailMessage: Double 'valueA'(0.123) is inside Double range [0.124;0.122]. Extra info goes here.*
