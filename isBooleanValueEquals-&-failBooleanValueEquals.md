[BooleanValueEqualsTest.java](https://github.com/KeldOelykke/FailFast/blob/master/Java/UnitTests/src/starkcoder/failfast/unit/primitives/booleans/BooleanValueEqualsTest.java):

	// 3rd - normal cases
	
	@Test(expected=FailFastException.class)
	public void testBooleanValueEqualsFailNoMessage() {
		boolean valueA = false;
		boolean valueB = valueA;
		try
		{
			if(checker.isBooleanValueEquals(this, valueA, valueB))
			{
				failer.failBooleanValueEquals(this, "valueA", "valueB");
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
	public void testBooleanValueEqualsFailMessage() {
		boolean valueA = true;
		boolean valueB = valueA;
		try
		{
			if(checker.isBooleanValueEquals(this, valueA, valueB))
			{
				failer.failBooleanValueEquals(this, "valueA", "valueB", "Extra info goes here");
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
	public void testBooleanValueEqualsNoFail() {
		boolean valueA = true;
		boolean valueB = !valueA;
		if(checker.isBooleanValueEquals(this, valueA, valueB))
		{
			failer.failBooleanValueEquals(this, "valueA", "valueB");
		}
		assertTrue("Expected valueA & valueB to pass the equals check", true);
		assertNull("Expected no registered exception in failer", failer.getFailFastExceptionOrNull());
	}

***

*BooleanValueEqualsTest.testBooleanValueEqualsFailNoMessage: boolean 'valueA'(false) is equal to boolean 'valueB'(false).*

*BooleanValueEqualsTest.testBooleanValueEqualsFailMessage: boolean 'valueA'(true) is equal to boolean 'valueB'(true). Extra info goes here.*

